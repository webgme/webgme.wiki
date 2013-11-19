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