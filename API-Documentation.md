This API will allow setting hierarchy's

# Set Hierarchy
## setHierarchy():
  Purpose of introduce to this method is to set the user in the hierarchy.
```http
POST /index.php?option=com_api&app=hierarchy&resource=hierarchy
```

## Request Params
| Param Name       | Mandatory | Comments |
| ---------------- | --------- |--------- |
| user_id          | YES`*`    | This defines user Id|
| reports_to       | YES`*`    | This will let you know the reportees|
| context          | NO        | This refers to define the context. E.g 'com_jticketing.event'|
| context_id       | NO        | This refers to define the context_id. E.g '5'|

> (`*`)Note:
     An asterisk(*) shows required fields.

## Response

| Response Param | Comment |
| -------------- | ------- |
| success | true/false |
| message | error message in case success is false  |
| data.results | Array containing a single [hierarchy object](#hierarchy-object-structure) in the case of success. Empty array in case of failure. |

### Hierarchy Object Structure
**Ideal Response**
```json
{  
   "data":{  
      "results":{  
         "annotation_id":"",
         "ordering":"",
         "state":"",
         "user_id":"",
         "content_id":"",
         "annotation":"",
         "privacy":"0",
         "annotation_date":"",
         "parent_id":"",
         "note":"",
         "user":{  
            "id":"",
            "name":"",
            "profile_link":"",
            "avatar":""
         }
      },
      "total":""
   }
}
```

# Get Hierarchy Tree
## setHierarchyTree():
  Purpose of introduce this method is to get the user’s hierarchy tree from all the integrations which return users object.
```http
POST /index.php?option=com_api&app=hierarchy&resource=hierarchy
```

## Request Params
| Param Name       | Mandatory | Comments |
| ---------------- | --------- |--------- |
| user_id          | YES`*`    | This defines user Id|
| context          | NO        | This refers to define the context. E.g 'com_jticketing.event'|
| context_id       | NO        | This refers to define the context_id. E.g '5'|
| level            | NO        | This will let you know the tree level. E.g. level-1|
> (`*`)Note:
     An asterisk(*) shows required fields.

## Response

| Response Param | Comment |
| -------------- | ------- |
| success | true/false |
| message | error message in case success is false  |
| data.results | Array containing a single [hierarchy tree object](#hierarchy-tree-object-structure) in the case of success. Empty array in case of failure. |

### Hierarchy Tree Object Structure
**Ideal Response**
```json
{  
   "data":{  
      "results":{  
         "annotation_id":"",
         "ordering":"",
         "state":"",
         "user_id":"",
         "content_id":"",
         "annotation":"",
         "privacy":"0",
         "annotation_date":"",
         "parent_id":"",
         "note":"",
         "user":{  
            "id":"",
            "name":"",
            "profile_link":"",
            "avatar":""
         }
      },
      "total":""
   }
}
```

# Get Reportees(Managers)
## getReportsTo():
  Purpose of introduce this method is to show the reportees(managers) in all the integrations which return reportees object.
```http
POST /index.php?option=com_api&app=hierarchy&resource=hierarchy
```

## Request Params
| Param Name       | Mandatory | Comments |
| ---------------- | --------- |--------- |
| user_id          | YES`*`    | This defines user Id|
| context          | NO        | This refers to define the context. E.g 'com_jticketing.event'|
| context_id       | NO        | This refers to define the context_id. E.g '5'|
| level            | NO        | This will let you know the tree level. E.g. level-1|

> (`*`)Note:
     An asterisk(*) shows required fields.

## Response

| Response Param | Comment |
| -------------- | ------- |
| success | true/false |
| message | error message in case success is false  |
| data.results | Array containing a single [reportees object](#reportees-object-structure) in the case of success. Empty array in case of failure. |

### Reports To Object Structure
**Ideal Response**
```json
{  
   "data":{  
      "results":{  
         "annotation_id":"",
         "ordering":"",
         "state":"",
         "user_id":"",
         "content_id":"",
         "annotation":"",
         "privacy":"0",
         "annotation_date":"",
         "parent_id":"",
         "note":"",
         "user":{  
            "id":"",
            "name":"",
            "profile_link":"",
            "avatar":""
         }
      },
      "total":""
   }
}
```