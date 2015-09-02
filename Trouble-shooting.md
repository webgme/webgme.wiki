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
-	Run “VsDevCmd.bat” file from C:\Program Files (x86)\Microsoft Visual Studio 12.0\Common7\Tools
-	Execute these commands: “npm install node-gyp –g; npm install bcrypt –g”
-	Then run “npm install webgme” and that should install it correctly 
