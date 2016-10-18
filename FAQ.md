**Q**: I'm working behind a proxy and `npm install` fails due to blocked `git://`-requests. How can I come around this?

**A**: The following command will reroute all `git://`-requests to `https`-requests: 

```git config --global url.https://github.com/.insteadOf git://github.com/```


======

**Q**: Is there a way to run the **plugins** from the **commandline** in webgme? How would I pass the plugin config?

**A**: There is a bin script at `webgme/src/bin/run_plugin.js`. It can be invoked through `npm run plugin -- --help`. The plugin config is passed via `-j, --pluginConfigPath [string]  Path to json file with plugin options that should be overwritten.`

======

**Q**: 
NASA wants to use webgme, at two of their sites Ames and Langley. They want to set up servers at both sites, but they also want to share projects/models between them - the "meta" is the same for both. (We supply the meta.)
What should I tell them how to do this?

**A**: 
The best would be to share the "meta" via a seed checked into the repo of the deployments.

There are two alternative paths to create the seed, i.e. the project that constitutes an empty project with only the "meta" defined.

1. Have just one seed containing the "meta" .
2. Have the seed using the seed from 1. as a library.

The advantage of 2. is that "meta" updates (mainly augmentations) could be handled automatically without any domain specific code. However that approach also require all plugins, decorators etc. that uses meta information to take into account that the language lives in a namespaced library. 

Sharing projects between deployments can be done by exporting a branch (as a webgmex file) and importing that seed.

Sharing models from within a project can (currently) only be done by providing a DSML-plugin that exports and imports models via a domain specific exchange format.

======

**Q**: It would be nice to have some way to visually distinguish connections from each other. i.e. if a component has multiple different connections, changing the color of the lines or something similar.

**A**: See discussion at [#1204](https://github.com/webgme/webgme/issues/1204)

======
