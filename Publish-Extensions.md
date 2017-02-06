Extension components generated with [webgme-cli](https://github.com/webgme/webgme-cli) contains metadata inside `webgme-setup.json`. This allows other repositories to import components from other repositories. The webgme-cli tool allows components to be imported from git repositories (e.g. github) and in an initial development phase that may very well do as long as the importer is aware of the location of the repository.

Once a set of components or domain has matured, it is recommended (if it's public and meant to be shared) to publish the repository as a node-module on [npmjs.org](https://www.npmjs.com/). That way the module can be versioned using [semantic versioning](http://semver.org/) and become visible for other webgme users/developers.

Follow the instruction below to make your repository visible at [webgme.org](https://webgme.org/?tab=extensions).

### Making a WebGME Module Visible to the Community
Before publishing a repository the content of it should be categorized into to one of these types, 'webgme-domain' or `webgme-extension`. 
