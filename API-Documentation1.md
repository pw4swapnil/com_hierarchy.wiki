This API(s) will allow(s) us to set and get hierarchy(s)

## Set Hierarchy
  Purpose of introduce to this method is to set the user in the hierarchy.
```http
POST /{{host}}/index.php?option=com_api&format=raw&app=hierarchy&resource=hierarchy
```

### Request Params
| Param Name       | Mandatory | Comments |
| ---------------- | --------- |--------- |
| user_id          | YES       | This defines user Id|
| reports_to       | YES       | This will let us know the managers|
| context          | NO        | This refers to define the context. e.g 'com_jticketing.event'|
| context_id       | NO        | This refers to define the context_id. e.g '5'|

### Response

| Response Param | Comment |
| -------------- | ------- |
| success | Boolean(true/false) |
| message | Error message in case success is false  |
| data.results | Array containing a single [hierarchy object](#hierarchy-object-structure) in the case of success. Empty array in case of failure. |

### Hierarchy Object Structure
**Ideal Response**
```json
{  
   "data":{  
      "results":{  
         "id":"",
         "user_id":"",
         "reports_to":"",
         "context":"",
         "context_id":"",
         "created_by":"",
         "modified_by":"",
         "created_date":"",
         "modified_date":"",
         "state":"",
         "note":""
      },
   }
}
```

**Flat-tree Response**
```json
{  
   "data":{  
      "results":[ 
		   {
	            "id": "",
		    "user_id": "",
		    "reports_to": "",
		    "context": "",
		    "context_id": "",
		    "created_by": "",
		    "modified_by": "",
		    "created_date": "",
		    "modified_date": "",
		    "state": "",
		    "note": ""
		   },
		   {
		    "id": "",
		    "user_id": "",
		    "reports_to": "",
		    "context": "",
		    "context_id": "",
		    "created_by": "",
		    "modified_by": "",
		    "created_date": "",
		    "modified_date": "",
		    "state": "",
		    "note": ""
		   },
		   {
		    "id": "",
		    "user_id": "",
		    "reports_to": "",
		    "context": "",
		    "context_id": "",
		    "created_by": "",
		    "modified_by": "",
		    "created_date": "",
		    "modified_date": "",
		    "state": "",
		    "note": ""
		   }
                ]
          }
   }
}
```
## Get Hierarchy Tree
  Purpose of introducing this method is to get the user(s) hierarchy tree from all the integrations which return users object.
  By default it will return level-1 hierarchy tree. If we pass Level=0 then it will return whole tree of the logged in user.
```http
GET /{{host}}/index.php?option=com_api&format=raw&app=hierarchy&resource=hierarchy
```

### Request Params
| Param Name       | Mandatory | Comments |
| ---------------- | --------- |--------- |
| user_id          | YES       | This defines user Id|
| context          | NO        | This refers to define the context. e.g 'com_jticketing.event'|
| context_id       | NO        | This refers to define the context_id. e.g '5'|
| level            | NO        | This will let us know the tree level. e.g level-1|

### Response

| Response Param | Comment |
| -------------- | ------- |
| success | Boolean(true/false) |
| message | Error message in case success is false  |
| data.results | Array containing a single [hierarchy tree object](#hierarchy-tree-object-structure) in the case of success. Empty array in case of failure. |

### Hierarchy Tree Object Structure
**Ideal Response**
```json
{
   "data":{  
      "results":[ 
		   {
	            "id": "",
		    "user_id": "",
		    "reports_to": "",
		    "context": "",
		    "context_id": "",
		    "created_by": "",
		    "modified_by": "",
		    "created_date": "",
		    "modified_date": "",
		    "state": "",
		    "note": ""
		   },
		   {
		    "id": "",
		    "user_id": "",
		    "reports_to": "",
		    "context": "",
		    "context_id": "",
		    "created_by": "",
		    "modified_by": "",
		    "created_date": "",
		    "modified_date": "",
		    "state": "",
		    "note": ""
		   },
		   {
		    "id": "",
		    "user_id": "",
		    "reports_to": "",
		    "context": "",
		    "context_id": "",
		    "created_by": "",
		    "modified_by": "",
		    "created_date": "",
		    "modified_date": "",
		    "state": "",
		    "note": ""
		   }
                ]
          }
}
```

## Get Managers(getReportsTo)
  Purpose of introduce this method is to show the Manager(s) in all the integrations which return manager(s) object.
```http
GET /{{host}}/index.php?option=com_api&format=raw&app=hierarchy&resource=managers
```

### Request Params
| Param Name       | Mandatory | Comments |
| ---------------- | --------- |--------- |
| user_id          | YES       | This defines user Id|
| context          | NO        | This refers to define the context. E.g 'com_jticketing.event'|
| context_id       | NO        | This refers to define the context_id. E.g '5'|
| level            | NO        | This will let you know the tree level. E.g. level-1|

### Response
| Response Param | Comment |
| -------------- | ------- |
| success | Boolean(true/false) |
| message | Error message in case success is false  |
| data.results | Array containing a single [manager object](#reports-to-object-structure) in the case of success. Empty array in case of failure. |

### Reports To Object Structure
**Ideal Response**
```json
{  
   "data":{  
      "results":[
              {"reports_to":"310"},
              {"reports_to":"311"},
              {"reports_to":"312"},
              {"reports_to":"313"}
             ]     
      }
   }
}
```