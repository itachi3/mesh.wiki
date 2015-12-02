Welcome to the mesh Api's world!

Mesh is a standalone storage service equipped with Neo4j which facilitates storing, retrieving and deleting of data. Data can be any of the native data types like Int, String, Boolean, List, etc and not documents.

##Request Headers
X-User-Agent : "agent-php" //Indicator of who is requesting for service

#Upload

###Request 
Method : POST

URI : v1/preferences

Request body : 

```json
{
"path" : "<path-to-data> eg: node1/node2/.../nodeN",
"data": {
  "key1":"<value1>",
  "key2":"<value2>",
  ...
  "keyN":"<valueN>"
}
}
``` 

###Response

**400** (Invalid header passed)

**201** Resource created 

#Download

###Request 
Method : GET

Given a path to data returns the possible children of the node along with the data stored in the node. 

URI : v1/preferences?path={path-to-data}

###Response

**400** (Invalid header passed)

**200** 
```json
{
"path" : "Node1/Node2/Node3",
"children":[
   "Node4", 
   "Node5"
   ],
"data" : {
  "key1":"<value1>",
  "key2":"<value2>",
  ...
  "keyN":"<valueN>"
}
}
```

#Delete
Requires a path to data and key to delete.

###Request 
Method : DELETE

URI : v1/preferences?path={path-to-data}&keys=1&keys=2...&keys=N

###Response

**400** (Invalid header passed), **404**

**200** Deleted