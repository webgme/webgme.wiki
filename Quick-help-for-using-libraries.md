# Necessary preparations
To leverage the most of library functions, keep the followings in mind:
* Only languages built on the same bases can be shared or used (so better start your projects from the same project seed for better compatibility)
* The same stands for example models, so those should use the same library (or compatible one), to allow sharing among projects
* A library is a sub-tree of the containment hierarchy so you better contain your language

# Basic scenarios
### Language share and update (We want to build several projects, that uses languageA): 
1. First we create the project (projectA) that defines the elements of languageA in a single container node
1. Whenever we want to use languageA, we uses the latest version of projectA as a seed for our new project (projectB)
1. If for some reason languageA has been updated in projectA, to keep our dependent projects (projectB) up-to-date we should export the container node of languageA as a library
1. With the library update function, we can update the languageA in our dependent project
1. !!! do not change languageA in your dependent project as those changes will be lost during the next library update!!!

### Sharing example models (We built a model of languageA in a dependent project, and we would like to have it in the original project as well)
1. We have our main project (projectA) and the dependent project (projectB) and they are compatible because they were built as shown in the previous scenario
1. We create a model in our dependent project (it should have a single entry-point in the containment hierarchy) (modelB)
1. To share or copy or move our modelB into the main project (projectA), first we have to export it as a library from the dependent project (projectB)
1. Then we should import it as a library into the main project (select the ROOT as a container, or better if you have a specific container node for all the models)
1. !!! if for some reason the version of languageA differs in the two projects, then during import the modelB will be converted into the version used by the destination project (so default values will be updated, if some concept was removed from the language, than all of its dependent will be removed from the modelB as well)!!!
1. if later the modelB gets updated in the dependent project, we can update it also in the main project by exporting it again and using the library update function (at the place of the import)
  
### Combininng two languages
1. We create our two language projects (languageA, languageB). To allow compatibility they should use the same project seed!
1. We want to create a project (projectC), that could leverage both languages, so we either use one of the language models as a seed, or **we start from the same seed they were built on**.
1. We create a container for the languages.
1. We import both languages into the project.
1. We are now able to create a model that uses elements from both languages or we can add new elements to this projects Meta based on the two languages
1. To allow future updates, we should not modify the original languages (languageA, languageB), but only extend them. We are however allowed to create new Meta sheets that has elements from the original languages and those informations will remain after any update (removed elements will be removed from these sheets as well).

# Notices
* updating a library will destroy the changes made in the destination container, so the best practice is to handle it as a read-only part of your dependent project
* after library update, in the dependent project's model, the following changes will happen:
 * if a concept is removed, then all of its instances will be removed automatically
 * if an attribute is removed, then the instances that used the default value will automatically lose that attribute, while the ones that changed it, will still have (and it will cause a Meta violation) the value.
 * if a Meta type lose its child, all instances will lost it as well automatically.
 * if an attributes default value changes, then only the ones that used the default value will have theirs changed
 * new attributes, concepts and children of Meta types will all automatically propagated to the instances