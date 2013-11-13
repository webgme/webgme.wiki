This page tries to summarize the available keywords in the JSON format of a webgme project.

### List of Keywords:
* **meta** - json object which collects the meta rules of an object it should be always applied to the data besides it
* **children** - json object which is a member of the meta object and describes the rules regarding the current object children
* **attributes** - json object, member of the meta object, this collects the rules of the ordinary attributes of the object, all possible attribute of  the object should be described here
* **pointers** - json object member of the meta object which collects the rules regarding the allowed and needed pointers and pointer lists of the object