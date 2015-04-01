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