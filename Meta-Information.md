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