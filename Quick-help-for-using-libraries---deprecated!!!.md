# This page is deprecated! Please visit [Libraries](https://github.com/webgme/webgme/wiki/Libraries) page.

# Necessary preparations
To leverage the most of library functions, keep the following considerations in mind:
* Only languages built on the same bases can be shared or used (so better start your projects from the same project seed for better compatibility)
* The same stands for example models, so those should use the same library (or compatible one), to allow sharing among projects
* A library is a sub-tree of the containment hierarchy, which should contain your language

# Basic scenarios
### Sharing and updating a language
We want to build several projects, that uses `languageA` .

1. First we create the project `projectA` that defines the elements of `languageA` in a single container (node)
1. Whenever we want to use `languageA`, we use the latest version of `projectA` as a seed for our new project `projectB`.
1. If for some reason `languageA` has been updated in `projectA`, to keep our dependent projects `projectB` up-to-date, we should export the container node of `languageA` as a library.
1. With the library update function, we can update `languageA` in our dependent project.
1. **Do not change languageA in your dependent project as those changes will be lost during the next library update!**

### Sharing example models
We built a model using `languageA` in a dependent project, and we would like to have it in the original project as well.

1. We have our main project `projectA` and the dependent project `projectB` and they are compatible because they were built as shown in the previous scenario.
1. We create a model in our dependent project `modelB`. Note: It should have a single entry-point in the containment hierarchy.
1. To share, copy, or move our `modelB` into the main project `projectA`, first we have to export it as a library from the dependent project `projectB`
1. Then we should import it as a library into the main project (select the ROOT as a container, or better if you have a specific container node for all the models)
1. **If for any reason the version of `languageA` differs in the two projects, then as part of the import process `modelB` will be converted into the version used by the destination project. (Thus, default values will be updated. If some concept was removed from the language, then all of its dependents will be removed from `modelB` as well)!**
1. If later the `modelB` is updated in the dependent project, we can update it also in the main project by exporting it again and using the library update function (at the place of the import)
  
### Combining two languages
1. We create our two language projects: `languageA` and `languageB`. To allow compatibility, they must use the same project seed.
1. We would like to create a project, called `projectC`, that could leverage both languages, so we either use one of the language models as a seed, or **we start from the same seed they were built on**.
1. We create a container for the languages.
1. We import both languages into the project.
1. Now we can create a model that uses elements from both languages or we can add new elements to the Meta of this project that are based on the two languages.
1. To allow future updates, we should **not** modify the original languages: `languageA` and `languageB`, but only extend them. However, we can create new Meta sheets that has elements from the original languages and that information will remain after any update (removed elements will be removed from these sheets as well).

# Remarks
* Updating a library will destroy the changes made in the destination container. The best practice is to handle it as a read-only part of your dependent project.
* Import and update library procedures are only able to check if the necessary base types (like FCO) are present in the destination project, so make sure that you **import a library only once** and you **always call the update on the proper container node**. 
* After a library update the following changes will happen in the dependent project's model:
 * If a concept is removed, then all of its instances will be removed automatically.
 * If an attribute is removed, then the instances that used the default value will automatically lose that attribute, while the ones that changed it, will preserve the value. **The latter one results in Meta violation.**
 * If a Meta type loses its child, all instances will lost it as well.
 * If the default value of an attribute changes, then only the ones that used the default value will have theirs changed.
 * New attributes, concepts, and children of Meta types will all automatically propagated to all instance models.