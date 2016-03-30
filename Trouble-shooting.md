Before trying to resolve any issues make sure you have the correct dependencies as described on top of the [main read-me](https://github.com/webgme/webgme/blob/master/README.md).

## Bower issue
Around version 1.5.0 it has been a reoccurring issue to install webgme as a dependency. The error looks something like this:
```
Failed at the webgme@1.6.0 postinstall script 'node ./node_modules/bower/bin/bower install && node ./u
This is most likely a problem with the webgme package,
not with npm itself.
Tell the author that this fails on your system:
    node ./node_modules/bower/bin/bower install && node ./utils/postinstall.js -c jsdoc_conf.json
```
It seems that if bower has never been installed on the machine something goes wrong in the sequence of installing the npm-packages and running the post-install script. A fix that seems to work is to install bower once, e.g. `npm install -g bower` (or `npm install bower` in any repository) and then install webgme again.

## Bcrypt issue

I previously had some trouble installing webgme from npm on my 64-bit Window 7 machine, following the steps in the Readme.  The bcrypt package required several other packages and tools which are not built in to the OS.  Here are the tools I installed and the steps I followed to finally have webgme running: 

Tools: 
-	Python 2.7 (version 3+ will not work)
-	Visual Studio 2013 Express (Other versions did not work for me)
-	Windows SDK for windows 7
-	Win64 OpenSSL with the latest version

Steps:
-	Install all packages mentioned above
-	Open "Developer Command Prompt for VS2013" as Administrator and use it as the terminal for all of the below commands
-	Run “VsDevCmd.bat” file from
 -       `cd C:\Program Files (x86)\Microsoft Visual Studio 12.0\Common7\Tools`
-	Execute these commands:
 -       `npm install -g node-gyp; npm install -g bcrypt`
-	Then run “npm install webgme” and that should install it correctly 

N.B. If you still get the following error (with multiple Visual Studios installed) for use the --msvs_version=2013 option when you do npm install, e.g. (also make sure to use the same version of bcrypt as webgme (@0.8.3):

- `npm --msvs_version=2013 install node-gyp`
- `npm --msvs_version=2013 install bcrypt`

```
C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120\Microsoft.Cpp.Platform.t
argets(64,5): error MSB8020: The build tools for v140 (Platform Toolset = 'v140
') cannot be found. To build using the v140 build tools, please install v140 bu
ild tools.  Alternatively, you may upgrade to the current Visual Studio tools b
y selecting the Project menu or right-click the solution, and then selecting "U
pgrade Solution...". [C:\Users\pmeijer\AppData\Roaming\npm\node_modules\bcrypt\
build\bcrypt_lib.vcxproj]
```



