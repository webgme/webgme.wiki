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