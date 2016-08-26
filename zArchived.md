# Deprecated Libs 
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

# Main Page
This wiki is for supporting the planning, design and development of a Web-based metaprogrammable and collaborative modeling environment (webgme).

* [[Project Name|Project-Name]]
* [[Maroti Notes|Maroti-Notes]]
* [[User Stories|User-Stories]]
* [[Distributed Operation|Distributed-Operation]]
* [[Datamodel|Datamodel]]
* [[Issues|Issues]]

### Product planning
* Diagramming in JS
  * https://www.lucidchart.com  
  * http://www.gliffy.com
* [[UX Design|ux-design]]
* [[Front end rearchitect|Front end rearchitect]]
* [[GME Services|GME Services]]
* [[GME App|GME App]]

### Resources
* [[Resources for JS Development|Resources-for-JS-development]]

### Specifications
* [[seedProject|specSeedProject]]
* [[fork|specFork]]
* [[rooms|specSocketIORooms]]

### Quick helps and guides
* [[Basic library usage|Quick-help-for-using-libraries]]

# GME Services
Server-side calls outside of the scope of model operations. 

## Project Services
- GET projects/list - returns list of all projects with metadata
- GET projects/show/:id - returns a project's metadata
- POST projects/import (projectName, metadata, projectJSON)
- GET projects/export/:id - exports a project as JSON/zip (all branches)
- POST projects/destroy (id)
- GET branches/show/:id - return branch's metadata
- GET branches/export/:id - exports a branch
- POST branches/destroy (id)

RESTful would be nice. Primarily b/c it would allow easier integration/use from other platforms, and it could be partially public (w/o auth).

### Project metadata schema:

- id (guid)
- name (human readable)
- description
- branches (with metadata)
- pointer with objectId to inside project for more metadata
- list if users and roles
- created date
- public flag
- last commit metadata:
   - timestamp
   - message
   - user
   - commitId

### Branch metadata schema:

- id (guid)
- name
- last commit metadata

##State model

## Welcome

An (anonymous) user has just landed. We do not know what this user can do here.

__Url:__ `/`

## 404

Content not found.

__Url:__ `/404`

## 401

Unauthorized error.

__Url:__ `401`

## Auth

Abstract state.

### Auth.Login

Login form.

__Url:__ `auth/login`

Redirects to Dashboard when successful.

### Auth.Register

Registration form.

__Url:__ `auth/register`

### Auth.PasswordReset

__Url:__ `auth/passwordReset`

### Auth.Logout

Redirects to Welcome.

__Url:__ `auth/logout`

## Dashboard

__Url:__ `/dashboard`

Access/manage projects and account.

### Dashboard.Account

Account information

__Url:__ `/dashboard/account`

### Dashboard.Account.Edit

Edit Account information/connect account at remote servers.

__Url:__ `/dashboard/account/edit`

### Dashboard.Projects

Show/manage projects (grouped by server)

__Url:__ `/dashboard/projects`

### Dashboard.Projects.CreateNew

__Url:__ `/dashboard/projects/:serverId/createNew`

### Dashboard.Projects.Show

Shows project meta data

__Url:__ `/dashboard/projects/:serverId/:projectId`

### Dashboard.Projects.Edit

Edit project meta data

__Url:__ `/dashboard/projects/:serverId/:projectId/edit`

### Dashboard.Projects.Destroy

Destroy project

__Url:__ `/dashboard/projects/:serverId/:projectId/destroy`

## Project

Abstract state. Redirects to default branch if not specified.
Open a project in view or edit mode depending on access rights.

__Url:__ `/project/:serverId/:projectId`

### Project.Commits

Commit history back from attribute specified. If no attribute, opens default branch.

__Url:__ `/project/:serverId/:projectId/commits/:branchNameOrCommitHash`

### Project.Commits

Commit history back from attribute specified. If no attribute, opens default branch.

__Url:__ `/project/:serverId/:projectId/commits/:branchNameOrCommitHash`

### Project.Commit

Open branch.

Abstract. Redirects to root if no object specified.

Shows diff of commit specified. If no attribute, opens default branch.

__Url:__ `/project/:serverId/:projectId/commit/:branchNameOrCommitHash`

### Project.Branches

List all branches

__Url:__ `/project/:serverId/:projectId/branches

### Project.View

__Url:__ `/project/:serverId/:projectId/view/:branchNameOrCommitHash/:objectPath`

### Project.Edit

__Url:__ `/project/:serverId/:projectId/edit/:branchNameOrCommitHash/:objectPath`

#UX Design

### Initial wireframe sketch (06/20/2012)

[[images/webgme_fw_sketch_1.jpg]]

#Three way merge

### General algorithm for merge (of branch 'their'{commit T} into branch 'our'{commit M})
1. We search the latest common ancestor commit of M and T => commit B [ if B = M we can fast-forward our branch to commit T ; if B = T then there is nothing to merge ]
1. We generate the difference B->M (mDiff) and the difference B->T (tDiff)
1. We try to concat tDiff to mDiff => cDiff(contains non-confilcted changes since B) + list of conflicts
1. If there were conflicts then we can re-apply them as resolution to cDiff => fDiff (resolved conflict which contains all approved changes)
1. As a final step we apply fDiff to commit B => commit F will be the new head of our branch

### Items of conflict-handling
During the concatenation of two differences we try to discover the conflicts between the two difference objects
* if the same attribute / registry / pointer of a node was modified, then it is a conflict and the user should decide which value should be handled as final
* if we try to update a node which (or any of its ancestors or containers) was previously removed, we got a conflict and the user should decide whether to keep the conflicted node or not (it is possible that the conflicted node is not the node where the actual change happened but some of its ancestor or container
* if we try to delete a node which (or any of its children or successor) was updated earlier, we got a conflict
* if we move a node which was moved earlier to another place, we get a conflict
* if the META rules of the node was previously changed so that the current modification would be invalid we did not get a conflict as this is 'only' META rule violation which should be handled separately

#Editing Resources

## Internals
- Not the only [JS Engine](http://en.wikipedia.org/wiki/JavaScript_engine) but probably the prime: http://code.google.com/p/v8/
- [A story of a C programmer writing JavaScript](http://blog.mrale.ph/post/12396216081/the-trap-of-the-performance-sweet-spot#comment-378875746) or how to write machine friendly super-effective code (when needed)
- [Performance](http://jsperf.com/)

## Coding
- [Essential design patterns](http://www.addyosmani.com/resources/essentialjsdesignpatterns/book/)
- [Object Oriented Programing](http://www.southsearepublic.org/tag/Object%20Oriented%20Javascript/read)

## Application architectures
- [Large-scale Javascript application architecture](http://speakerdeck.com/u/addyosmani/p/large-scale-javascript-application-architecture)
- [For module-based development](http://requirejs.org/)
- http://rawkes.com/blog/2011/09/23/a-look-inside-rawkets-ongamestart-2011

## Follow them
- http://paulirish.com/
- http://addyosmani.com/blog/
- https://twitter.com/#!/mrdoob

#Editing Meta Information
This page tries to summarize the available keywords in the JSON format of a webgme project.

### List of Keywords:
* **meta** - object which collects the meta rules of an object it should be always applied to the containing object
   * **children** - object which is a member of the meta object and describes the rules regarding the children of the object
      * items - array of [json-reference objects](http://tools.ietf.org/html/draft-pbryan-zyp-json-ref-03) or null, if null it means the object cannot have children, otherwise it contains the ancestor of the allowed children
      * min - integer which tells the minimum number of children allowed
      * max - integer for the maximum allowed number of children
      * minItems - array of integer which should be consonant with the _types_ and tells the minimum of each type of possible child (if a value is -1 then it means there is no restriction for the given type other than the _min_ itself)
      * maxItems - same as _minItems_ for the maximum allowed children
   * **attributes** - object, member of the meta object, this collects the rules of the ordinary attributes of the object, all possible attribute of  the object should be described here (every member of this field should be a valid [json-schema](www.json-schema.org) which describes the [valid](http://geraintluff.github.io/tv4/) attribute)
   * **pointers** - object member of the meta object which collects the rules regarding the allowed and needed pointers and pointer lists of the object (the following keywords can be used under a given named pointer description - see [example](https://github.com/webgme/webgme/wiki/Meta-Information) )
      * types - array of json reference objects which describes what could be the ancestor of the valid target(s)
      * min - integer which tells the minimum amount of allowed targets for the pointer/pointer-list
      * max - integer about the maximum allowed number of targets
      * minItems - array of integer which should be consonant with the _types_ and tells the minimum amount of each target type (if the value is -1 then there is no limitation for the given allowed target type)
      * maxItems - same as _minItems_ but it describers the maximum allowed amounts
* **base** this json reference object defines the ancestor of the object
* **registry** this object container has all the information which is not model related but purely connected to the visualization of the object/project

#User stories
On this page we try to capture the lessons learned from and by users of legacy GME. Please, remove all references to actual projects & sponsors before posting to this page.

## Project 1
### Scalability
* Analysis strength comes from tight coupling – model not easily divided. 
* Due to tight coupling, model control passed via online repo
* Many extraction/re-import steps
* Inefficient handling of instances means using references, that means much more “bookkeeping” for interpreters

### Visualization
* Hierarchy is good for modeling, bad for visualization
* Always generating Excel, Graphviz, Visio, etc.
* Huge learning curve for new users

### Multi-user
* Had to limit to 3 users, serialized

## Project 2

###Scalability
* Project may have ~10,000 components in library
* Project may have ~1,000 designs, each with 1000’s of components and 10,000’s of connections
* We use references instead of instances: smaller footprint, but more “bookkeeping” and much higher complexity for interpreters, also less intuitive model for users

###Visualization
* Good Design Space Models and Design Models use lots of hierarchy
* Lots of “port forwarding” to cross levels of hierarchy
* Hard for user to keep track of, error-prone
* Hard to communicate content to others

###Desired:
* Way to define “custom” visualizations: Tree/Table view, cross-hierarchy “flat” views
* Way to view several levels of hierarchy: establish connections directly, zoom in and out by changing no. of levels seen

###Distribution of effort
* Currently, lots of “sandboxing” and merging
* Tight coupling makes model division hard

###Wishlist
* Good library-like capability: Refreshable, Partial loading
* Efficient instances/subtypes
* Paradigm embedded in model
* Custom visualizations/docking windows
* Multi-user support
* Ability to view multiple levels of hierarchy / reduce “port forwarding” headaches
* Some XML-based model export should be retained
* More persistent, reliable GUIDs

#Name of project
We are actively looking for a good project/product name. This page is for recording ideas and preferences.
Note, there are two groups of name candidates. There is a strong incentive to keep/decorate the 'GME' name for the new web-based tool, so the first group of names follow this requirement. In the second category we collected "unrestricted" ideas.

## GME-themed names
* GMEnext
* GMEMAX
* GME-X
* GMEScape
* GMEmosa
* GMEnova (novaGME)
* GMEEng
* GMEprime
* GMEforge
* GMEhub
* GMElab
* GMEfab
* OpenGME
* CCGME (explanation?)
* GMEScale
* MultiGME

##  Other candidates
* Metator
* Metafor
* Metalon
* Metamatix
* MEMOSA
* Metagram


#specSocketIORooms
right now this page only collects notes regarding the upcoming socket.io refactoring:
- each room should represent a branch
- two level rooms are needed (one for the project and a sub-room for the branch)
- we have to fix the reconnection issues (right now the socket.io:manager is not used at all, but we could gain from it)
- as there are no option to have multiple layer of rooms, we need both namespaces and rooms:
 - this means that we should have a namespace for every project and then a room for every branch, based on the proposed valid API calls we might want to consider branch rooms and user rooms
 - branch rooms would be good for online collaborative work
 - user rooms would be good for having a dedicated 'branch' and working on that without any disturbance and after finishing we can try to merge our work to some public branch or 'publishing' it as a new branch so we can continue later
- as we should use namespaces this means that the user can open many projects at the same time, but he will get one project per channel (multiple socket.io connection will be established). this also means that we will have a global namespace for project manipulation and eventing
- Valid API calls on different levels:
 - global: list projects, create project, delete project
 - namespace: [connecting to the namespace equivalent to current openProject], useBranch (join room / create room), closeBranch (leave room), listBranches (list rooms), createBranch(create room, from other branch or commit, public/private)
 - rooms: update (branch)
- As we will have different namespaces, this means that we can separate the global eventing from the branch eventing (like there will be a /news namespace, so the project navigator can use a client actor, which solely have a connection to the /news namespace and all rooms and all related actions will send a message to the /news - on the server side, so everyone can be noticed about any project / branch updates
- Unfortunately the underlying state machines will not be more simple, but we can separate them and we can also introduce waiting lists so that we will avoid any race conditions (though we still cannot avoid conflicts, but that is just the nature of online collaboration)

#specSeedProject
- [X] created
- [ ] reviewed
- [ ] implemented

## Description
The **seed project** functionality is intended to let the user quickly instantiate projects from snapshots of other projects (either from the database or from the file system). It is very similar to the **create from file** functionality, but in this case the user will only set the source of the new project instead of giving the whole serialized form. 
## Parameters
- **type**: file / db the file means that the seed can be found on the filesystem, the db menas that the seed is an already existing project
- **seedName**: seed project's name (either a project name or a file name)
- the following parameters are meaningful only if the type of the fork is 'db'
 - **seedBranch**: the name of the source branch [`master` by default]
 - **seedCommit**: the hash of the source commit **[has precedence over the seedBranch parameter]**
- **projectName**: the name of the `toBeCreated` project
- **branch**: the `toBeCreated` branch [`master` by default]

The parameters can be given to the rest command `seedProject` as URI parameters.

## Possible HTTP results
- **200**: the request has been processed successfully, the created project can be accessed
- **400**: the request has some parameter missing or the user tries to overwrite another project
- **401**: the authentication of the user failed, either because he cannot be located or he has no access to the database at all (if the user identification or session identification was missing, then the request could be re-tried after those gaps filled)
- **403**: the user does not have the necessary user rights to execute the command
- **404**: the seed cannot be found / the given branch or commit of the seed cannot be found
- **500**: internal error, parameters and necessary user rights were good, though some internal procedure failed during the new project creation (additional information can be found in the response body)

## Example URL
`http://webgme.org/rest/seedProject?type=db&seedName=SignalFlowSystem&seedBranch=master&projectName=MySFS`

This request will copy the latest state of the project's master 'SignalFlowSystem' in the database and create the `MySFS` project with a `master` branch from it.

## Client API
The function signature on the client:
`seedProjectAsync(parameters, callback)` where the `parameters` is a JSON object having the exact same properties as the URL parameters described above. The `callback` is a function, which is called whenever the server finishes with the task and responds. A single error object will be passed to the `callback` call which will represent the HTTP status. The error object will be null if the status was **200**.
## Seeds from the file system
The server will allow the use of seeds if they are configured in the gmeConfig. First you have to enable the use of file seeds by setting the `gmeConfig.seedProjects.enabled` to `true`. Then to configure a seed, you will need to add its containing directory to the `gmeConfig.seedProjects.basePaths` array. The array will contain the directory `webgme/seeds` by default where you can find the provided basic seeds. As the seeds have to have unique names and the search for a given seed will go sequentially among the directories you may need to clear the default array or put your entry at the beginning of it.

#Naba notes

##Cyphy-influenced ideas
- Extendible search facilities
- Notification architecture
- Project breadcrumb UI module
   - inline search
   - last update and create

# specFork
- [X] created
- [ ] reviewed
- [ ] implemented

## Description
The **fork** functionality is intended to fork a complete project (with all of its available history and branches) as it is on GitHub.

## Parameters
- **source**: the name of the source project
- **target**: the name of the `toBeCreated` project

The parameters can be given to the rest command 'fork' as URI parameters.

## Possible HTTP results
- **200**: the request has been processed successfully, the created project can be accessed
- **400**: the request has some parameter missing or the user tries to overwrite some other project
- **401**: the authentication of the user failed, either because he cannot be located or he has no access to the database at all (if the user identification or session identification were missing, then the request could be re-tried after those gaps filled)
- **403**: the user does not have the necessary user rights to execute the command
- **404**: the source project cannot be found / the given branch or commit of the source cannot be found

## Example URL
`http://webgme.org/rest/fork?source=SignalFlowSystem&target=MySFS`

This request will create a complete copy of the database collection of the project 'SignalflowSystem' under the project name 'MySFS', which newly created project will have the same branches, commits and history as the source one.

## Client API
The function signature on the client will be the following:
`forkAProjectAsync(parameters,callback)` where the `parameters` is a JSON object having the exact same properties as the URL parameters described above. The `callback` is a function, which is called whenever the server finishes with the task and responds. A single error object will be passed to the `callback` call which will represent the HTTP status. The error object will be null if the status was **200**.

## Restrictions / Current Limitations
- The server will read the source project for branches and last commits of the branches and then perform a database copy on the entire collection. After the copy is finished it will remove all branch pointers from the newly created project and insert the ones read before the copy was issued. This means that it is possible that the collection will have new objects regarding new commits, which have arrived after the fork was issued, but we do not guarantee their consistency. We do not handle them at all. On the other hand, the copied states of the branches should be as consistent as it was in the source project.

# Meta Information
```
{
  "name":"project",
  "base":"#folder",
// Inherited from #folder
//  "meta" : {
//    "children": {
//      "types":[{"$ref":"#fco"},{"$ref":"#folder"}],
//    },
//    "attributes":{
//      "name":{"type":"string"}
//    },
//    "pointers": {
//      "base":{}
//    }
//  },
  "children":[
    {
      "name":"SC",
      "base":{"$ref":"#statechart"},
// Inherited from #statechart
//      "meta" : {
//        "children": {
//          "types":[{"$ref":"#state"},{"$ref":"#transition"}],
//        },
//        "attributes":{
//          "name":{"type":"string"}
//        },
//        "pointers": {
//          "base":{}
//        }
//      },
      "children":[
        {
          "name":"S1",
          "base":{"$ref":"#state"},
// Inherited from #state
//          "meta" : {
//            "children": {
//              "types":null,
//            },
//            "attributes":{
//              "name":{"type":"string"}
//            },
//            "pointers": {
//              "base":{}
//            }
//          },
        },
        {
          "name":"S2",
          "base":{"$ref":"#state"},
// Inherited from #state
//          "meta" : {
//            "children": {
//              "types":null,
//            },
//            "attributes":{
//              "name":{"type":"string"}
//            },
//            "pointers": {
//              "base":{}
//            }
//          },
        },
        {
          "name":"t1",
          "base":{"$ref":"#transition"},
// Inherited from #transition
//          "meta" : {
//            "children": {
//              "types":null,
//            },
//            "attributes":{
//              "name":{"type":"string"}
//            },
//            "pointers": {
//              "base":{},
//              "src":{"types":[{"$ref":"#state"}],"min":1,"max":1},
//              "dst":{"types":[{"$ref":"#state"}],"min":1,"max":1}
//            }
//          },
        },
        {
          "name":"t2",
          "base":{"$ref":"#transition"},
          // Inherited from #state
//          "meta" : {
//            "children": {
//              "types":null,
//            },
//            "attributes":{
//              "name":{"type":"string"}
//            },
//            "pointers": {
//              "base":{}
//            }
//          },
        },
        {
          "name":"t1",
          "base":{"$ref":"#transition"},
// Inherited from #transition
//          "meta" : {
//            "children": {
//              "types":null,
//            },
//            "attributes":{
//              "name":{"type":"string"}
//            },
//            "pointers": {
//              "base":{},
//              "src":{"types":[{"$ref":"#state"}],"min":1,"max":1},
//              "dst":{"types":[{"$ref":"#state"}],"min":1,"max":1}
//            }
//          },
        }
      ]
    }
  ]
},
{
  "name":"meta",
  "base":{"$ref":"#folder"},
// Inherited from #folder
//  "meta" : {
//    "children": {
//      "types":[{"$ref":"#fco"},{"$ref":"#folder"}],
//    },
//    "attributes":{
//      "name":{"type":"string"}
//    },
//    "pointers": {
//      "base":{}
//    }
//  },
  "children":[
    {
      "id":"statechart",
      "name":"statechart",
      "base":{"$ref":"#fco"},
// Inherited from #fco
//      "meta" : {
        "children": {
          "types":[{"$ref":"#state"},{"$ref":"#transition"}],
        },
//        "attributes":{
//          "name":{"type":"string"}
//        },
//        "pointers": {
//          "base":{}
//        }
//      },
    },
    {
      "id":"state",
      "name":"state",
      "base":{"$ref":"#fco"},
// Inherited from #fco
//      "meta" : {
        "children": {
          "types":null,
        },
//        "attributes":{
//          "name":{"type":"string"}
//        },
//        "pointers": {
//          "base":{}
//        }
//      },
    },
    {
      "id":"transition",
      "name":"transition",
      "base":{"$ref":"#fco"},
// Inherited from #fco
//      "meta" : {
        "children": {
          "types":null,
        },
//        "attributes":{
//          "name":{"type":"string"}
//        },
//        "pointers": {
//          "base":{}
            "src":{"types":[{"$ref":"#state"}],"min":1,"max":1},
            "dst":{"types":[{"$ref":"#state"}],"min":1,"max":1}
//        }
//      },
    }
  ]
},
{
  "name":"metameta",
  "base":null,
  "children":[
    {
      "id":"fco",
      "name":"fco",
      "base":null,
      "meta" : {
        "children": {
          "types":[{"$ref":"#fco"}],
        },
        "attributes":{
          "name":{"type":"string"}
        },
        "pointers": {
          "base":{}
        }
      }
    },
    {
      "id":"folder",
      "name":"folder",
      "base":null,
      "meta" : {
        "children": {
          "types":[{"$ref":"#fco"},{"$ref":"#folder"}],
        },
        "attributes":{
          "name":{"type":"string"}
        },
        "pointers": {
          "base":{}
        }
      }      
    }
  ]
}
```

# Meeting Notes
_And other random ideas..._

## Relations/associations
Both sides ("pointers and collections") should be stored explicitly, to be scalable.

## Object identifiers
GUIDs
RelID
* pro: optimized way to store subtypes/instances (should not be copied until not changed)
* con: id changes if the objects is moved, variable length identifiers

## Libraries
One option is to be able to create references acros projects. But then what happens with the "collection side of relations" ?
The metamodel (or compiled meta) can be just a library in the current project. (Thus, we would always use the proper version of the meta if we go back in history).

## Offline operation
The client (browser) side remains the same, and the server infrastructure (or part of it) will be installed on the local machine. 

## Server Side
As a start: it should have the original "Core" functionality with notifications and inheritance (to be able to build a leaner "MGA" layer preferably in the browser).

First steps: let's try out java (on a raw TCP socket with no apache support)

# Requirements

# Tree browsers #

## Containment tree ##

- use logger to log messages
- expand
    - load children asynchronously indicate loading is in progress
    - add event watchers on node changes
- collapse
    - remove event watchers
- accept keyboard shortcuts
    - navigate with keyboard arrows
    - copy
    - paste
    - duplicate element
- drag & drop item(s) to other visualizers
- select object
- select multiple objects
- rename element
- duplicate element
- events
    - onCreate - creates an element based on the parentId and basedId (use: GMEConcepts.canCreateNode(id) function for verification)
    - onCopy - get selected ids
    - onPaste - pass id list
    - onDeleteNode - selected ids (use: GMEConcepts.canDeleteNode(id) function for verification)
    - onNodeDoubleClick - set global active object id to the double clicked node's id
- watch global active object change and select that object in the tree
- expand tree based on a set of expanded ids given
- collapse all elements
- collapse all elements in sub tree
- openIn[Visualizer] - Crosscut or SetEditor
- tree icon
    - get treeIcon from meta model if defined
    - apply treeIcon color on icon if defined

### Tree browser Settings

- Revealing source in tree browser (and vice-versa)
- Filtering (don't show connections)
- List meta sheets for instances


## Status bar

- get rid off branch selector
- consolidate connected and in-sync status flags (probably 3 is enough)
- out sync should block further edits/warn user
- why should we able to disable keyboard shortcuts? maybe add help button instead
- display what keyboard shortcuts are
- turn debug level off, show it in debug mode only (it needs to go under console settings one console panel is added)
- show list of other users viewing/editing same project/branch

# Property grid #

- read-only attributes
- type support
    - string
    - boolean
    - number
    - asset
    - hierarchical types
    - drop down list of values
    - single selection of values
    - multiple selection of values
    - color with color picker
    - date/time

## GME specific property grid ##

- ID + copy permanent object link
- Guid + copy guid
- reset to default
- if no object is selected then show a text: 'No active object.'

### Attributes ###

- name
- asset
    - upload new file
    - download asset
    - copy asset value/url?
- color
    - copy value (hex)

### Pointers ###

- show to pointers with link + navigation to object
- show all from pointers + navigation to objects

### Registry ###

- position
- decorator
- icons
- etc.

# Maroti Notes

## Object identifiers inside references
If a model reference is used, then interpreter writers have to know the reference object and the model port to uniquely identify a reference port. One could use instances instead of references, which makes a deep copy and each contained object will have its own identifier. However, that requires lot of space when one wants to refer to huge models. Possible solutions:

* Create a partial deep copy (for ports and such) for references and use the identifiers of these partial copies
* Do not use GUID for object identifiers, but use some PATH notation. This way arbitrary deep objects can be referenced without creating duplicate objects in the deep copy.

## Waste of memory to store instances
Sometimes people just want to have a local copy of a model so they can locally navigate it and maybe update some attributes of the mode. 

* Currently we do a full deep copy and update all objects when the type changes. We could instead create placeholder objects (with their identifiers and pointers to their type) and add attributes and other stuff only when needed. This would require merging of locally stored stuff and stuff comping from the type, but maybe this is an advantage (it is clear from where the value is coming from). There are problems with lists e.g. if one deletes an atom inside a subtype. Is this possible?
* Creating instances is like creating branches for a type repository. We could store these like in GIT, only those objects need to be stored that are changed. This would be very efficient. When the type (possibly in a library) is changed and we want to bring those changes to our project, then this becomes a merge (our "instance" branches of the old "type" master is merged with the new "type" master).

## Create instances/pointers without shift/alt/ctrl magic combinations
If a model can only contain a specific type of submodel (e.g. only references are allowed), then the use should not be required to do the right special key combination during drag and drop, but the ordinary drag and drop should do the right thing. If there are multiple possibilities, then a selection menu could be provided: create a referece, subtype, instance, etc.

## Project/repository/library organization
Are these concepts useful or we want something different? A repository contains many projects, it can be shared or private. A project contains models only from a well defined (set of) metamodels. Projects can be checked out/in merged and reverted.  Maybe we want model level checkout/revert semantics. A library is a read only part of a project which can be automatically updated to the latest version.

## Using GIT style database backend
The current GME stores only the parent/type/etc pointers and never the corresponding children/instances/etc lists. This makes lookup of children costly, because we need a SQL SELECT command to find all children, which is not going to scale. If we store both the pointers and corresponding lists, then adding a new instance object will require creating a new copy of the type object and consequently we need to create a copy of all instances so they point to the right type object. Maybe the GIT style of storing ONLY lists is the right solution. Here, multiple versions of an object can share the same children/instance. Of course we loose the notion of a parent/type, since that is not well defined (multiple possible answers exists depending on the current version). However, I think this is the way to go: we want very cheap modifications of objects: e.g. adding a new child/instance. As written above, we do not need to create a deep copy for an instance.

## Storing only the children-type references is not enough in a GIT style database if objects can have two parent-type pointers.
Imagine that we have four models A, B, C and D then we have two pointers P and Q in C and D that pointing to A and B respectively. Imagine further that P and Q are of the same type and have the same data and stored as a single object X in the GIT database. Then we have to instances of X, one with (C parent and A pointer) and (D parent and B pointer). But the pointer-children and containment-children lists this information cannot be recovered as we might have (C,B) and (D,A) instead.

## Meta as a library
The metamodel can be a library that contains all objects that can be instantiated. This could support metamodel migration, but connections and other stuff can be problematic. On the other hand, using a library and displaying it as a toolbox could also be very useful. 

## Removing objects from territory
We cannot reliably remove objects from the territory since it might have circular references. It requires garbage collection (mark all objects unreachable and walk the object graph with the pattern). Even if we do this maintenance at every modification, it is still garbage collection, and I did not find any way to use reference counting to remove objects from territories.

## Visiting object hierarchies with pattern
A pattern cannot escape a subtree only trough the parent reference or other collections or references. We really must understand how to avoid revisiting an unmodified portion of the object graph to speed up the updates (and not potentially rescan the whole object graph)

# Issues

## #1: Storing visual properties of pointers

Where will store visualization related properties of pointers be stored(i.e. visualizing an inheritance relationship between two data object requires widget specific properties to be persisted. Where will that information going to be stored?)

## #2: Global / widget specific visualization properties

Visualization specific properties like:
- Position
- Rotation
- Background-color
- etc...

Are these properties going to be global properties of an object or widget specific local properties stored on a per-widget basis?
Pros and cons
Global: i.e. position: 
- the same object will be displayed at the exact same coordinates in each widget that supports positioning --> it is obvious for the user to recognize the items if a view changes but the items' position are the same
- it might not be possible to display the items at the exact same location in each and every widget
- if one widget updates the position it will be updated in each widget
Local:
- more difficult for the users to understand the model if the items are displayed in a different position in each separate view
- widget-specific modifications do not bother other widgets
- sync?


# Front end rearchitect
##Goals

* Improved usability.
* Increased stability and robustness.
* Intuitive features.
* Have a repository of reusable components for domain-specific app builders.

##Methods

* Cleaning up MVC concepts.
* Separate code-base into multiple repositories.
* Modularizing and harmonizing UI-components.
* Separating and modularizing services. 
* Creating intuitive service APIs.
* Eliminating duplicated code.
* Introducing build/automated tests (code analysis/functional).

##Organizational concepts

###Repositories

####[ISIS UI Components](https://github.com/vu-isis/isis-ui-components)

* Non-GME specific AngularJS ui building blocks:
  * hierarchical-menu
  * contextmenu
  * dropdown-navigator
  * filter-input
  * search-box
  * tree-navigator
  * property-grid
  * value-widgets
  * item-list
  * simple-dialog
  * panels

####GME Services

* A new set of Angular modules wrapping GME core and server interactions.

####GME Server

* Server code (out of scope of refactoring).
* Core library  (out of scope of refactoring).
* Everything form old WebGME repository that is not refactored into GME-app.

####GME App

* New AngularJS GME web-app and its components.
* Uses GME Core, GME Servives and ISIS-ui-components as libraries.

##Roadmap

* 10/2014: 
  * All (most of) isis-ui-components in production state.
  * Basic set of GME Services.
  * Skeleton of GME App.

* 11/2014: 
  * Working GME App.
  * Elaboration of GME Services.
  * Wrapping non-refactored components (eg. DiagramEditor) for GME App

* 12/2014: 
  * Beta release of GME Services and GME App

# Distributed operation

## Use cases
* Completely offline mode: server is installed locally, model repository is stored locally
* Synchronized mode: server is central (user needs browser only), user is working in the 'main' branch
* Batch mode: server is central (user needs browser only), user is working on a separate branch
* Read-only (publishing) mode: to show the current state of the model (eg.: embedded in a page)

We need to support merges on the server (between branches) and from the local repo to a server branch. This is very similar to the git model. When merging, we might want to preserve the transactions of the branches, so the entire merge operation will need a "higher" transaction (nested transaction - these could be used to mark the implicit transactions if we require the addons and mga to start a nested transaction if modifications are made).

Good overview(s) of model diff and merge approaches:

* [Diff and Merge Support for Model Based Development](http://fileadmin.cs.lth.se/cs/Personal/Lars_Bendix/Publications/BE08a/cvsm-final.pdf)

* [Read papers from 2008] (http://www.labri.fr/perso/xblanc/index.php?page_name=research)

Undo: no matter what mode is in use, we will provide a filter on the transaction log (show all changes, show only the user's cahnges, etc.) and will try to replay the inverse of the commit (delta) if undo is requested. This is 'virtual undo', and it can fail like any normal operation.


# DataModel

## Goal
The goal of the datamodel is to maintain an object hierarchy (e.g. folders, models, references) where nodes have some attributes and are connected with the following one-to-many relationships:

* the usual parent-children relationship,
* pointer-collection relationships, and
* support prototypal inheritance (prototype-subtypes relationship).

The datamodel must support the following list of operations: 

1. node attribute change (must be propagated to subtypes),
2. node delete (children are also deleted, must be propagated to subtypes, pointers pointing to deleted objects become null),
3. create a new node (must be propagated to subtypes)
4. copy a node (this is conceptually a hierarchical copy, most be propagated to subtypes, pointers are copied, but collections are not),
5. create a subtype node (same as a copy, but children subtype objects must maintain a link to the children of the prototype object),
6. move a node (pointers and collections must be preserved, the changes are propagated to subtypes),

The datamodel must also allow/support the following hierarchy level operations:

7. multiuser access, concurrent editing (changes must be propagated to active editors)
8. user level undo and redo (each user has a separate undo queue of limited size)
9. version control (snapshots created for backup or for interpreters to have a consistent view)
10. branching and merging (must be light weight operations)
11. importing other projects/libraries (automatic merging and replacement of old version)

On the client side, only a subset of the object hierarchy will be loaded because of memory and network bandwidth constraints. However, we would like to execute the operations on the client side as much as possible to give immediate feedback to the user. Even on the server side we do not want to keep all objects in memory. 

The main goal is to design a datamodel that allows the execution of basic editing operations (1-6) without loading large number of new objects from the database. In particular, the speed and efficiency of the copy/move/subtype operations should not depend on the number of contained objects, nor should it require to load all contained children into memory. Similarly, changing attributes (or any other structural changes) should not require to load all subtypes transitively of the given prototype to propagate changes.

## Database Objects

>     node object:
>         (id: hash)
>         children map: relid -> node hash
>         attributes map: name -> value
>         collections map: target hash -> collector hash

## Memory Objects

>     node object:
>         (id: memory)
>         hash: hash string
>         parent: node object
>         children map: relid -> node object or hash string
>         attributes map: name -> value
>         pointers map: name -> collector object or hash
>
>     collector object:
>         (id: memory)
>         node: node object
>         name: string
>         parent: collector object
>         parent relid: string
>         children map: relid -> collector object or hash string
