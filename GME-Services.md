# GME Services
Server-side calls outside of the scope of model operations. 

## Project Services
- __GET projects/list__ - returns list of all projects with metadata
- __GET projects/show/:id__ - returns a project's metadata
- __POST projects/import (projectName, metadata, projectJSON)__
- __GET projects/export/:id__ - exports a project as JSON/zip (all branches)
- __POST projects/destroy (id)__ 
- __ GET branches/show/:id__ - return branch's metadata
- __ GET branches/export/:id__ - exports a branch
- __ POST branches/destroy (id)__

RESTful would be nice. Primarily b/c it would allow easier integration/use from other platforms, and it could be partially public (w/o auth).

### Project metadata schema:

- id (guid)
- name (human readable)
- description
- branches (with metadata)
- pointer with objectId to inside project for more metadata
- list if users and roles
- created date
- last commit metadata:
   - timestamp
   - message
   - user
   - commitId

### Branch metadata schema:

- id (guid)
- name
- last commit metadata