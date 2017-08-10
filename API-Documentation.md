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
| reports_to       | YES`*`    | This should let you know the reportees|
| context          | NO        | This refers to define the context. E.g 'com_jticketing.event'|
| context_id       | NO        | This refers to define the context_id. E.g '5'|


> (`*`)Note: 
1. 'content_id' is required, if 'URL' ,'element' and 'element_id' are blank.
2. Param 'URL' is required, if 'element' and 'element id' is blank vice versa.

## Response

| Response Param | Comment |
| -------------- | ------- |
| success | true/false |
| message | error message in case success is false  |
| data.results | Array containing a single [Annotation Object](#annotation-object-structure) in case of success. Empty array in case of failure. |

### Annotation Object Structure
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