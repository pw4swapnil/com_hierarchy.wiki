This API will allow setting hierarchy's

# Set Hierarchys

## setHierarchys():
    Purpose of introduce to this method is to set the user in the hierarchy.
```http
POST /index.php?option=com_api&app=hierarchy&resource=hierarchy
```

## Request Params
| Param Name       | Mandatory | Comments |
| ---------------- | --------- |--------- |
| user_id          | YES`*`    | This annotation interact with this content id|
| reports_to       | YES       | E.g collaborator, reviewer|
| context          | YES`*`    | This refers to content|
| context_id       | YES`*`    | This refers to content|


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
**`Deprecated Response`**
```json
{
    "err_msg": "",
    "err_code": "",
    "response_id": "",
    "api": "",
    "version": "",
    "data": {
        "result": {
            "data": {
                "results": {
                    "id": "",
                    "ordering": "",
                    "state": "",
                    "user_id": "",
                    "content_id": "",
                    "annotation": "",
                    "privacy": "0",
                    "annotation_date": "",
                    "parent_id": "",
                    "note": "",
                    "user": {
                        "id": "",
                        "name": "",
                        "profile_link": "",
                        "avatar": ""
                    },
                    "annotation_html": "",
                    "is_mine": "",
                    "annotation_id": ""
                },
                "total": ""
            },
            "success": ""
        }
    }
}
```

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