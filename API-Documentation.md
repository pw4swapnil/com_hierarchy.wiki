This API will allow setting hierarchy's

# Set Hierarchy
## setHierarchy():
  Purpose of introduce to this method is to set the user in the hierarchy.
```http
POST /{{host}}/index.php?option=com_api&app=hierarchy&resource=hierarchy
```

## Request Params
| Param Name       | Mandatory | Comments |
| ---------------- | --------- |--------- |
| user_id          | YES       | This defines user Id|
| reports_to       | YES       | This will let you know the reportees|
| context          | NO        | This refers to define the context. E.g 'com_jticketing.event'|
| context_id       | NO        | This refers to define the context_id. E.g '5'|

## Response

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

# Get Hierarchy Tree
## getHierarchyTree():
  Purpose of introduce this method is to get the user’s hierarchy tree from all the integrations which return users object.
```http
GET /{{host}}/index.php?option=com_api&app=hierarchy&resource=hierarchy
```

## Request Params
| Param Name       | Mandatory | Comments |
| ---------------- | --------- |--------- |
| user_id          | YES       | This defines user Id|
| context          | NO        | This refers to define the context. E.g 'com_jticketing.event'|
| context_id       | NO        | This refers to define the context_id. E.g '5'|
| level            | NO        | This will let you know the tree level. E.g. level-1|

## Response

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
      "results":{  
		   [{
	            "id": "1",
		    "user_id": "310",
		    "reports_to": "310",
		    "context": "com_jticketing.event",
		    "context_id": "1",
		    "created_by": "0",
		    "modified_by": "0",
		    "created_date": "2014-10-31 08:03:55",
		    "modified_date": "2014-10-31 08:03:55",
		    "state": "0",
		    "note": ""
		   },
		   {
		    "id": "33",
		    "user_id": "310",
		    "reports_to": "311",
		    "context": "com_jgive.donation",
		    "context_id": "5",
		    "created_by": "0",
		    "modified_by": "0",
		    "created_date": "2017-08-09 12:02:34",
		    "modified_date": "2014-10-31 08:03:55",
		    "state": "0",
		    "note": ""
		   },
		   {
		    "id": "34",
		    "user_id": "310",
		    "reports_to": "312",
		    "context": "com_jgive.donation",
		    "context_id": "5",
		    "created_by": "0",
		    "modified_by": "0",
		    "created_date": "2017-08-09 12:02:34",
		    "modified_date": "2014-10-31 08:03:55",
		    "state": "0",
		    "note": ""
		   }]
                }
          }
   }
}
```

# Get Reportees(Managers)
## getReportsTo():
  Purpose of introduce this method is to show the reportees(managers) in all the integrations which return reportees object.
```http
GET /{{host}}/index.php?option=com_api&app=hierarchy&resource=hierarchy
```

## Request Params
| Param Name       | Mandatory | Comments |
| ---------------- | --------- |--------- |
| user_id          | YES       | This defines user Id|
| context          | NO        | This refers to define the context. E.g 'com_jticketing.event'|
| context_id       | NO        | This refers to define the context_id. E.g '5'|
| level            | NO        | This will let you know the tree level. E.g. level-1|

## Response

| Response Param | Comment |
| -------------- | ------- |
| success | Boolean(true/false) |
| message | Error message in case success is false  |
| data.results | Array containing a single [reportees object](#reports-to-object-structure) in the case of success. Empty array in case of failure. |

### Reports To Object Structure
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
         }
      }
   }
}
```