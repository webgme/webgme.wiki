Since v2.11.0 webgme supports grouping of projects by the field `kind` under `projectData.info.kind`. The intended use of kind is to enable grouping of projects based on the domain. The generic UI supports binding a kind of projects to a specific layout and some ui-components offers configurations based on kind too, search for "byProjectKind" in [DefaultComponentSettings.json](https://github.com/webgme/webgme/blob/master/config/componentsGenericUIDefaults.json) for details.

The project kind enables multiple domains with different ui settings to live on the same deployment.

### Developers
#### Getting the project kind
- From a project - [`getProjectInfo`](https://editor.webgme.org/docs/source/Project.html#getProjectInfo__anchor) contains the kind under `result.info.kind`.
- From REST API - [`api\projects(\:ownerId\:projectName`)](https://editor.webgme.org/developer/api) contains the kind under `result.info.kind` 
- From the client API clientAPI - use `client.getProjectInfo()` for same result as above or `client.getActiveProjectKind()`.

#### Setting the project kind
- From REST API - [patch(`api\projects\:ownerId\:projectName`)](https://editor.webgme.org/developer/api)


At project seeding/import - It will be resolved in the following order based on type of seeding.
##### DB-seed (from existing project in database):
  1. `parameters.kind`
  2. the one defined for the project.
##### File-seed:
  1. `parameters.kind`
  2. the one defined in the webgmex-file
  3. the name of the seed (e.g. `'EmptyProject'`).
##### Import from blob
  1. `parameters.kind`
  2. the one defined in the webgmex-file.

**Note** that when a project is exported - the one defined in the project will stick to the webgmex-file (unless `parameters.kind` is explicitly passed).