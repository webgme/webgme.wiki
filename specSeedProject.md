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