Extension components generated with [webgme-cli](https://github.com/webgme/webgme-cli) contains metadata inside `webgme-setup.json`. This allows other repositories to import components from other repositories. The webgme-cli tool allows components to be imported from git repositories (e.g. github) and in an initial development phase that may very well do as long as the importer is aware of the location of the repository.

Once a set of components or domain has matured, it is recommended (if it's public and meant to be shared) to publish the repository as a node-module on [npmjs.org](https://www.npmjs.com/). That way the module can be versioned using [semantic versioning](http://semver.org/) and become visible for other webgme users/developers.

Follow the instruction below to make your repository visible [here](https://webgme.org/?tab=extensions).

## Making a WebGME Module Visible to the Community
### Domain or Extension?
Before publishing a repository the content of it should be categorized as a `webgme-domain` or `webgme-extension`.
___
##### WebGME Domain
A domain is always defines a meta-model (distributed as a seed), and is typically associated with some domain specific visualization and/or interpretation via some plugin.

A simple example of this is [webgme-finite-state-machine](https://www.npmjs.com/package/webgme-finite-state-machine), that contains a seed with the meta-model, a domain specific decorator for the diagram-designer and plugin that generates executable code.

___
##### WebGME Extension
An extension is more or less domain-independent. It could require that a certain attribute is defined meta-model, but does not enforce any domain specific semantics on the models. 

The extension could contain a single component, a range of independent components, e.g. [webgme-ui-components](https://github.com/webgme/ui-components), or a set of dependent component that together forms an entire feature, (e.g. [webgme-constraint-checker](https://github.com/webgme/constraint-checker).
___

A side-node... It may very well be that a repository that started out as a domain ended up containing components that are more or less domain independent. In that case it might be worth migrating those pieces over to a separate repository and include them from the main repository. That way those components can be maintain independently and reused outside of the initial domain.

### Conventions before Publishing
Before publishing the package, the `README` should clearly state how to bring the components together (typically the commands used from webgme-cli) and which configurations can or need to be set in order for the extension to work. It's also a good idea to state which external dependencies (beyond the ones needed for a webgme app in general) are needed, e.g. some analysis tool, some database etc.

With a decent looking `README` and a decision of which category the repository belongs.
 1. Add the [keywords](https://docs.npmjs.com/files/package.json#keywords) `webgme` and one of `webgme-domain` and `webgme-extension` (depending on the category) in your `package.json`.
 2. Make sure your `package.json` additionally contains the following fields: [name](https://docs.npmjs.com/files/package.json#name), [description](https://docs.npmjs.com/files/package.json#description), [version](https://docs.npmjs.com/files/package.json#version), [repository](https://docs.npmjs.com/files/package.json#repository)

### How To Publish

[See the detailed instructions (video included!) at npmjs.org](https://docs.npmjs.com/getting-started/publishing-npm-packages)



