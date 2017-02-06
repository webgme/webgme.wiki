Extension components generated with [webgme-cli](https://github.com/webgme/webgme-cli) contains metadata inside `webgme-setup.json`. This allows other repositories to import components from other repositories. The webgme-cli tool allows components to be imported from git repositories (e.g. github) and in an initial development phase that may very well do as long as the importer is aware of the location of the repository.

Once a set of components or domain has matured, it is recommended (if it's public and meant to be shared) to publish the repository as a node-module on [npmjs.org](https://www.npmjs.com/). That way the module can be versioned using [semantic versioning](http://semver.org/) and become visible for other webgme users/developers.

Follow the instruction below to make your repository visible [here](https://webgme.org/?tab=extensions).

### Making a WebGME Module Visible to the Community
Before publishing a repository the content of it should be categorized as a `webgme-domain` or `webgme-extension`.

##### WebGME Domain
___
A domain is always defines a meta-model (distributed as a seed), and is typically associated with some domain specific visualization and/or interpretation via some plugin. A simple example of this is [webgme-finite-state-machine](https://www.npmjs.com/package/webgme-finite-state-machine), that contains a seed with the meta-model, a domain specific decorator for the diagram-designer and plugin that generates executable code.
___

##### WebGME Extension
___
An extension is more or less domain-independent. It could require that a certain attribute is defined meta-model, but does not enforce any domain specific semantics on the models. The extension could contain a single component, a range of independent components, e.g. [webgme-ui-components](https://github.com/webgme/ui-components), or a set of dependent component that together forms an entire feature, (e.g. [webgme-constraint-checker](https://github.com/webgme/constraint-checker).
___

In both cases, before publishing the package, the `README` should clearly state how to bring the components together and which configurations can or need to be set.

