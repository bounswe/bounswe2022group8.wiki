This page contains list of pages and API documentation of our practice-app in CMPE352. We built an API named practice_app(?) and we build also a web application that uses functions of the API. Both frontend and the RESTful API are served on the Amazon Web Services.

It can be accessed on ... **(fill here after deployment)**
 
Path for the API is .../api/v1/  **(fill here after deployment)**

# Contents 
* [Art Item Endpoints](https://github.com/bounswe/bounswe2022group8/wiki/Practice-App---API-Documentation#art-item-endpoints)
  * [Get All Art Items](https://github.com/bounswe/bounswe2022group8/wiki/Practice-App---API-Documentation#get-all-art-items)
  * [Get Art Item by ID](https://github.com/bounswe/bounswe2022group8/wiki/Practice-App---API-Documentation#get-art-item-by-id)
  * [Delete Art Item by ID](https://github.com/bounswe/bounswe2022group8/wiki/Practice-App---API-Documentation#delete-art-item-by-id)
  * [Get Art Items of the User by ID](https://github.com/bounswe/bounswe2022group8/wiki/Practice-App---API-Documentation#get-art-items-of-the-user-by-id)
  * [Get Art Items of the User by Username](https://github.com/bounswe/bounswe2022group8/wiki/Practice-App---API-Documentation#get-art-items-of-the-user-by-username)
  * [Create an Art Item](https://github.com/bounswe/bounswe2022group8/wiki/Practice-App---API-Documentation#create-an-art-item)
* [User Endpoints](https://github.com/bounswe/bounswe2022group8/wiki/Practice-App---API-Documentation#user-endpoints)
  * [Get All Users](https://github.com/bounswe/bounswe2022group8/wiki/Practice-App---API-Documentation#get-all-users)
  * [Create a User](https://github.com/bounswe/bounswe2022group8/wiki/Practice-App---API-Documentation#create-a-user)
  * [Get User by ID](https://github.com/bounswe/bounswe2022group8/wiki/Practice-App---API-Documentation#get-user-by-id)
  * [Delete User by ID](https://github.com/bounswe/bounswe2022group8/wiki/Practice-App---API-Documentation#delete-user-by-id)
  * [Get User by Username](https://github.com/bounswe/bounswe2022group8/wiki/Practice-App---API-Documentation#get-user-by-username)
  * [Get User by Credentials](https://github.com/bounswe/bounswe2022group8/wiki/Practice-App---API-Documentation#get-user-by-credentials)

* [Comment Endpoints](https://github.com/bounswe/bounswe2022group8/wiki/Practice-App---API-Documentation#comment-endpoints)
  * [Get Comments Of Art Item](https://github.com/bounswe/bounswe2022group8/wiki/Practice-App---API-Documentation#get-comments-of-art-item)
  * [Post Comment on Art Item](https://github.com/bounswe/bounswe2022group8/wiki/Practice-App---API-Documentation#post-comments-on-an-art-item)
  * [Delete Comment with given id](https://github.com/bounswe/bounswe2022group8/wiki/Practice-App---API-Documentation#delete-comment-with-given-id)
* [Tag Endpoints]()
  * [Search by tag](https://github.com/bounswe/bounswe2022group8/wiki/Practice-App---API-Documentation#search-by-tag)
  * [Search by tag keyword](https://github.com/bounswe/bounswe2022group8/wiki/Practice-App---API-Documentation#search-by-tag-keyword)
  * [List all tags](https://github.com/bounswe/bounswe2022group8/wiki/Practice-App---API-Documentation#list-all-tags)
  * [Create a new tag](https://github.com/bounswe/bounswe2022group8/wiki/Practice-App---API-Documentation#create-a-new-tag)
  * [Delete tag by id](https://github.com/bounswe/bounswe2022group8/wiki/Practice-App---API-Documentation#delete-tag-by-id)
* [Follow Endpoints](https://github.com/bounswe/bounswe2022group8/wiki/Practice-App---API-Documentation#follow-endpoints)
  * [Follow a user](https://github.com/bounswe/bounswe2022group8/wiki/Practice-App---API-Documentation#follow-a-user)
  * [List followers of a user](https://github.com/bounswe/bounswe2022group8/wiki/Practice-App---API-Documentation#list-followers-of-a-user)
  * [List followings of a user](https://github.com/bounswe/bounswe2022group8/wiki/Practice-App---API-Documentation#list-followings-of-a-user) 
 
* [External APIs](https://github.com/bounswe/bounswe2022group8/wiki/Practice-App---API-Documentation#external-apis)
  * [Episodes Endpoint](https://github.com/bounswe/bounswe2022group8/wiki/Practice-App---API-Documentation#episodes-endpoint)
  * [Questions Endpoint](https://github.com/bounswe/bounswe2022group8/wiki/Practice-App---API-Documentation#questions-endpoint)


# Art Item Endpoints
## Get All Art Items
 ```GET api/v1/artitems/```  

* **Author:** _Karahan Sarıtaş_
* **Definition:** _Returns all of the art items in the system._ 

Example Response Body: 
```javascript
[
    {
        "id": 4,
        "title": "stars3",
        "description": "same",
        "owner": {
            "id": 3,
            "username": "hamdi.tanpınar",
            "name": "Ahmet Hamdi",
            "surname": "Tanpınar"
        },
        "tags": [
            {
                "id": 3,
                "tagname": "#oilpaint",
                "description": "oil painting",
                "created_at": "2022-05-11T22:08:48.709491Z",
                "updated_at": "2022-05-11T22:08:48.709491Z"
            }
        ],
        "artitem_image": "/media/artitem/Sky-Stars-Pattern-0_KeX7p27.jpg"
    }
]
```

* **Responses:**  <br>
**200:** "OK" 
Search is successful, list of json objects are returned as above.<br>









## Get Art Item by ID
 ```GET api/v1/artitems/<int:id>```  

* **Author:** _Karahan Sarıtaş_
* **Definition:** _Returns the art item with the provided ID._ 

Example Response Body: 
```javascript
{
    "id": 2,
    "title": "Stars",
    "description": "stars in the sky",
    "owner": {
        "id": 1,
        "username": "joel.miller",
        "name": "Joey",
        "surname": "Miller"
    },
    "tags": [
        {
            "id": 3,
            "tagname": "#oilpaint",
            "description": "oil painting",
            "created_at": "2022-05-11T22:08:48.709491Z",
            "updated_at": "2022-05-11T22:08:48.709491Z"
        }
    ],
    "artitem_image": "/media/Sky-Stars-Pattern-0.jpg"
}
```
* **Parameters**

 |  **Parameter**  | **Description** |  **Parameter Type** | **Data Type** | 
 |  :----:        |  :----:   |  :----: | :----: |  
 |  artitem_id |   ID of an art item    |  Path | Integer |
 
* **Responses:** <br>
**200:** "OK" <br>
Search is successful, list of json objects are returned as above. <br>
**404:** "Not Found": "Any art item with the given ID doesn't exist." <br>







## Delete Art Item by ID
 ```DELETE api/v1/artitems/<int:id>```  

* **Author:** _Furkan Keskin_
* **Definition:** _Delete an art item with the given ID of the art item._ 


* **Parameters**

 |  **Parameter**  | **Description** |  **Parameter Type** | **Data Type** | 
 |  :----:        |  :----:   |  :----: | :----: |  
 |  artitem_id |   ID of an art item    |  Path | Integer |


* **Responses:** 

**204:** "_NO CONTENT_" <br>
Example Response Body: 
```javascript

```

**404:** "_NOT FOUND_" <br>
Example Response Body:
```javascript
{
    "Not Found": "Any art item with the given ID doesn't exist."
}
```












## Get Art Items of the User by ID
 ```GET api/v1/artitems/users/<int:id>```  

* **Author:** _Karahan Sarıtaş_
* **Definition:** _Return the art items of a user whose ID is provided._ 

Example Response Body: 
```javascript
[
    {
        "id": 3,
        "title": "stars2",
        "description": "same thing",
        "owner": {
            "id": 4,
            "username": "vince",
            "name": "Vincent",
            "surname": "Van Gogh"
        },
        "tags": [
            {
                "id": 3,
                "tagname": "#oilpaint",
                "description": "oil painting",
                "created_at": "2022-05-11T22:08:48.709491Z",
                "updated_at": "2022-05-11T22:08:48.709491Z"
            }
        ],
        "artitem_image": "/media/artitem/Sky-Stars-Pattern-0.jpg"
    },
    {
        "id": 5,
        "title": "randomart",
        "description": "blah blah",
        "owner": {
            "id": 4,
            "username": "vince",
            "name": "Vincent",
            "surname": "Van Gogh"
        },
        "tags": [
            {
                "id": 3,
                "tagname": "#oilpaint",
                "description": "oil painting",
                "created_at": "2022-05-11T22:08:48.709491Z",
                "updated_at": "2022-05-11T22:08:48.709491Z"
            }
        ],
        "artitem_image": "/media/artitem/defaultart.jpg"
    }
]
```
* **Parameters**

 |  **Parameter**  | **Description** |  **Parameter Type** | **Data Type** | 
 |  :----:        |  :----:   |  :----: | :----: |  
 |  user_id |   ID of the user |  Path | Integer |
 
* **Responses:** <br>
**200:** "OK" <br>
Search is successful, list of json objects are returned as above. <br>
**404:** "Not Found": "Any user with the given ID doesn't exist." <br>













## Get Art Items of the User by Username
 ```GET api/v1/artitems/users/username/<str:username>```  

* **Author:** _Karahan Sarıtaş_
* **Definition:** _Return the art items of a user whose ID is provided._ 

Example Response Body: 
```javascript
[
    {
        "id": 3,
        "title": "stars2",
        "description": "same thing",
        "owner": {
            "id": 4,
            "username": "vince",
            "name": "Vincent",
            "surname": "Van Gogh"
        },
        "tags": [
            {
                "id": 3,
                "tagname": "#oilpaint",
                "description": "oil painting",
                "created_at": "2022-05-11T22:08:48.709491Z",
                "updated_at": "2022-05-11T22:08:48.709491Z"
            }
        ],
        "artitem_image": "/media/artitem/Sky-Stars-Pattern-0.jpg"
    },
    {
        "id": 5,
        "title": "randomart",
        "description": "blah blah",
        "owner": {
            "id": 4,
            "username": "vince",
            "name": "Vincent",
            "surname": "Van Gogh"
        },
        "tags": [
            {
                "id": 3,
                "tagname": "#oilpaint",
                "description": "oil painting",
                "created_at": "2022-05-11T22:08:48.709491Z",
                "updated_at": "2022-05-11T22:08:48.709491Z"
            }
        ],
        "artitem_image": "/media/artitem/defaultart.jpg"
    }
]
```
* **Parameters**

 |  **Parameter**  | **Description** |  **Parameter Type** | **Data Type** | 
 |  :----:        |  :----:   |  :----: | :----: |  
 |  username |   username of the user |  Path | String |
 
* **Responses:** <br>

**200:** "OK" <br>
Search is successful, list of json objects are returned as above. <br>
**404:** "Not Found": "Any user with the given ID doesn't exist." <br>










## Create an Art Item
```POST api/v1/artitems/```

* **Author:** _Karahan Sarıtaş_
* **Definition:** _Create an art item for the given user with given parameters._ 

Example Response Body: 
```javascript
[
    {
        "id": 3,
        "title": "stars2",
        "description": "same thing",
        "owner": {
            "id": 4,
            "username": "vince",
            "name": "Vincent",
            "surname": "Van Gogh"
        },
        "tags": [
            {
                "id": 3,
                "tagname": "#oilpaint",
                "description": "oil painting",
                "created_at": "2022-05-11T22:08:48.709491Z",
                "updated_at": "2022-05-11T22:08:48.709491Z"
            }
        ],
        "artitem_image": "/media/artitem/Sky-Stars-Pattern-0.jpg"
    },
    {
        "id": 5,
        "title": "randomart",
        "description": "blah blah",
        "owner": {
            "id": 4,
            "username": "vince",
            "name": "Vincent",
            "surname": "Van Gogh"
        },
        "tags": [
            {
                "id": 3,
                "tagname": "#oilpaint",
                "description": "oil painting",
                "created_at": "2022-05-11T22:08:48.709491Z",
                "updated_at": "2022-05-11T22:08:48.709491Z"
            }
        ],
        "artitem_image": "/media/artitem/defaultart.jpg"
    }
]
```
* **Parameters**

|  **Parameter**  | **Description** |  **Parameter Type** | **Data Type** | 
|  :----:        |  :----:   |  :----: | :----: |  
|  title|  Title of the art item |  Body | String |
|  description |   Description about an art item |  Body| String|
|  owner |   ID of the owner |  Body | Integer |
|  tags|   list of IDs of tag(s) or a single tag ID |  Body | List of Integers or Integer|
|  artitem_image |  Base64 decoded version of an image file |  Body | String|

Example body:
```
{"title" : "Portrait of Joel Miller",
        "description" :"Joel Miller from TLOU universe.",
        "owner": 1,
        "tags": 1,
        "artitem_image": 
        "data:image/jpeg;base64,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"
        }
```

This creates an art item with the title: "Portrait of Joel Miller", description: "Joel Miller from TLOU universe.". It will assign this art item to the user with ID 1 and also attach a tag with ID 1. You can check the image by using this [BASE64 Decoder](https://codebeautify.org/base64-to-image-converter). Although this looks complex, actually end-user is just expected to provide the image by drag&drop. From Frontend to Backend, base64 encoding/decoding is performed. That's why in the intermediate step (in REST API) we expect the encoded version of the image. All this procedure is hidden from the end user.

 
* **Responses:** <br>
**201:** "CREATED" <br>
Search is successful, list of json objects are returned as above. <br>
**400:** "BAD REQUEST": It returns the specific error why this is a bad request. Bad request can occur because of missing required fields: **title**, **description**, **owner**.<br> **tag** and **artitem_image** fields are not required. If not provided, **artitem_image** defaults to **artitem/defaultart.jpg**<br>






# User Endpoints
## Get All Users
 ```GET api/v1/users/```  

* **Author:** _Furkan Keskin_
* **Definition:** _Returns all of the users in the system._ 

* **Responses:** 

**200:** "OK" <br>

Example Response Body: 
```javascript
[
    {
        "id": 1,
        "username": "joel.miller",
        "name": "Joey",
        "surname": "Miller",
        "follower": [],
        "following": [
            {
                "id": 2,
                "username": "Ivan.Aivazovsky",
                "name": "Ivan",
                "surname": "Aivazovsky"
            }
        ],
        "email": "joeyy@hotmail.com",
        "profile_image": "/media/avatar/None_thumb-114074.jpg",
        "created_at": "2022-05-11T13:13:22.704185Z",
        "updated_at": "2022-05-17T23:54:55.142630Z"
    },
    {
        "id": 2,
        "username": "Ivan.Aivazovsky",
        "name": "Ivan",
        "surname": "Aivazovsky",
        "follower": [
            {
                "id": 1,
                "username": "joel.miller",
                "name": "Joey",
                "surname": "Miller"
            }
        ],
        "following": [],
        "email": "ivan@marine.com",
        "profile_image": "/media/avatar/None_WhatsApp_Image_2022-02-21_at_16.29.36.jpeg",
        "created_at": "2022-05-11T13:14:14.715533Z",
        "updated_at": "2022-05-11T13:14:14.716570Z"
    }
]

```

## Create a User
 ```POST api/v1/users/```  

* **Author:** _Furkan Keskin_
* **Definition:** _Creates a user with given parameters._ 

* **Parameters**

|  **Parameter**  | **Description** |  **Parameter Type** | **Data Type** | 
|  :----:        |  :----:   |  :----: | :----: |  
|  username |  Username of the user |  Body | String |
|  password |  Password of the user |  Body | String |
|  name     |  Name of the user     |  Body | String |
|  surname  |  Surname of the user  |  Body | String |
|  email    |  Email of the user    |  Body | String |
|  profile_image |  Base64 decoded version of an image file |  Body | String |

* **Responses:** 

**201:** "_CREATED_" <br>
Example Response Body: 
```javascript
{
    "id": 7,
    "username": "narcose",
    "name": "ufuk",
    "surname": "atay",
    "follower": [],
    "following": [],
    "email": "horizon@gmail.com",
    "profile_image": "/media/avatar/profiledef.png",
    "created_at": "2022-05-18T20:35:24.932213Z",
    "updated_at": "2022-05-18T20:35:24.932213Z"
}
```

**400:** "_BAD REQUEST_": The cause of this error can be: user did not fill all fields, entered invalid data, or tried to retrieve a username that is already taken. <br>
Example Response Body: 
```javascript
[
    "Username is already taken"
]

```









## Get User by ID
```GET api/v1/users/<int:id>``` 


* **Author:** _Furkan Keskin_
* **Definition:** _Get a user with the given user ID._ 

* **Parameters**

 |  **Parameter**  | **Description** |  **Parameter Type** | **Data Type** | 
 |  :----:        |  :----:   |  :----: | :----: |  
 |  user_id |   ID of the user |  Path | Integer |

* **Responses:** 

**200:** "_OK_" <br>
Example Response Body: 
```javascript
{
    "id": 25,
    "username": "k.dot",
    "name": "Kendrick",
    "surname": "Lamar",
    "follower": [
        {
            "id": 4,
            "username": "vince",
            "name": "Vincent",
            "surname": "Van Gogh"
        }
    ],
    "following": [],
    "email": "kung_fu_kenny@hotmail.com",
    "profile_image": "/media/avatar/decode_kxXcGqH.png",
    "created_at": "2022-05-18T12:30:01.697196Z",
    "updated_at": "2022-05-18T12:30:01.697196Z"
}

```

**404:** "_NOT FOUND_" <br>
Example Response Body:
```javascript
[
    "Not Found:",
    "Any user with the given ID doesn't exist."
]
```





## Delete User by ID
```DELETE api/v1/users/<int:id>``` 

* **Author:** _Furkan Keskin_
* **Definition:** _Delete a user with the given user ID._ 

* **Parameters**

 |  **Parameter**  | **Description** |  **Parameter Type** | **Data Type** | 
 |  :----:        |  :----:   |  :----: | :----: |  
 |  user_id |   ID of the user |  Path | Integer |

* **Responses:** 

**204:** "_NO CONTENT_" <br>
Example Response Body: 
```javascript

```

**404:** "_NOT FOUND_" <br>
Example Response Body:
```javascript
[
    "Not Found:",
    "Any user with the given ID doesn't exist."
]
```

## Get User by Username
``` GET api/v1/users/username/<str:username>/ ```

* **Author:** _Serhat Hebun Şimşek_
* **Definition:** _Get a user with the given username_ 

* **Parameters**

 |  **Parameter**  | **Description** |  **Parameter Type** | **Data Type** | 
 |  :----:        |  :----:   |  :----: | :----: |  
 |  username |   Username of the user |  Path | String |

* **Responses:** 
**200:** "_OK_" <br>
Example Response Body:
```javascript
{
    "id": 4,
    "username": "vince",
    "name": "Vincent",
    "surname": "Van Gogh",
    "follower": [],
    "following": [
        {
            "id": 1,
            "username": "joel.miller",
            "name": "Joey",
            "surname": "Miller"
        }
    ],
    "email": "[vincent@gmail.com](mailto:vincent@gmail.com)",
    "profile_image": null,
    "created_at": "2022-05-11T22:17:09.448355Z",
    "updated_at": "2022-05-11T22:18:15.740086Z"
}
```

**404:** "_NOT FOUND_" <br>
Example Response Body: 
```javascript
[
    "Error, user not found!"
]
```



## Get User by Credentials
```GET api/v1/user/<str:username>/<str:password>``` 

* **Author:** _Doğukan Türksoy_
* **Definition:** _Get a user with the given username and password._ 

* **Parameters**

 |  **Parameter**  | **Description** |  **Parameter Type** | **Data Type** | 
 |  :----:        |  :----:   |  :----: | :----: |  
 |  username |   Username of the user |  Path | String |
 |  password|   Password of the user |  Path | String |
* **Responses:** 

**404:** "_NOT FOUND_" <br>
Example Response Body: 
```javascript
[
    "Any user with the given credentials doesn't exist."
]
```

**200:** "_OK_" <br>
Example Response Body:
```javascript
{
    "id": 15,
    "username": "dogukan.turksoy",
    "name": "adfadf",
    "surname": "adfadf",
    "follower": [],
    "following": [],
    "email": "[adfadf@adfadf.com](mailto:adfadf@adfadf.com)",
    "created_at": "2022-05-20T08:42:24.575757Z",
    "updated_at": "2022-05-20T08:42:24.575757Z"
}
```
# Comment Endpoints
## Get Comments Of Art Item
 ```GET api/v1/comments/artitem/<int:id>```  
* **Author:** _Sinem Koçoğlu_ 
* **Definition:** _Returns all the comments of the art item with given id_ 
* **Parameters:**  

| Parameter |  Description |  
|  :----:  |  :----:   |  
| _id_ |   _Id of art item_  |  

* **Responses:** 

**200:** "OK" <br>

Example Response Body: 
```javascript
[
    {
        "id": 1,
        "body": "Wow, it's wonderful.",
        "commented_by": 1,
        "commented_on": 1,
        "created_at": "2022-05-11T13:18:11.419638Z",
        "updated_at": "2022-05-11T13:18:11.419638Z"
    },
    {
        "id": 2,
        "body": "Fantastic.",
        "commented_by": 2,
        "commented_on": 1,
        "created_at": "2022-05-15T13:18:11.419638Z",
        "updated_at": "2022-05-15T13:18:11.419638Z"
    }
]
```

**404:** "NOT_FOUND" <br>
Example Response Body:
```javascript

```


## Post comments on an Art Item
 ```POST api/v1/comments/artitem/<int:id>```  
* **Author:** _Sinem Koçoğlu_ 
* **Definition:** _Create comment on the art item with given id_ 
* **Parameters:**  

| Parameter |  Description |  
|  :----:  |  :----:   |  
| _id_ |   _Id of the art item_  |  


* **Responses:** 

**201:** "_CREATED_" <br>
Example Response Body: 
```javascript
[
    {
        "id": 3,
        "body": "What an amazing work.",
        "commented_by": 1,
        "commented_on": 1,
        "created_at": "2022-05-17T13:18:11.419638Z",
        "updated_at": "2022-05-17T13:18:11.419638Z"
    }
]
```

**400:** "_Bad Request_" <br>
Example Response Body:
```javascript

```

## Delete Comment with given id
 ```GET api/v1/users/<int:id>/comment/<int:commentid>```  
* **Author:** _Sinem Koçoğlu_ 
* **Definition:** _Delete the comment with given commentid posted by the user with given id_ 
* **Parameters:**  

| Parameter |  Description |  
|  :----:  |  :----:   |  
| _id_ |   _Id of user_  |  
| _commentid_ |   _Id of the comment_  |  


* **Responses:** 

**204:** "_NO CONTENT_" <br>
Example Response Body: 
```javascript

```

**404:** "_NOT FOUND_" <br>
Example Response Body:
```javascript

```


# Tag Endpoints
## Search by tag

```GET api/v1/searchbytag/<str:tag>```

* **Author:** _Elif Bayraktar_ 
* **Definition:** _Returns all of the art items that include the given tag in their **tags** field._ 

* **Parameters**

 |  **Parameter**  | **Description** |  **Parameter Type** | **Data Type** | 
 |  :----:        |  :----:   |  :----: | :----: |  
 |  tag |  Takes the **name** of the tag from the user.  |  Path | String |

* **Responses:** 
**200:** "_OK_": This is the case when both the tag and at least one ArtItem with the given tag exist.   
Example Response Body: (_tag = "#oilpaint"_) `(%23oilpaint in the URL)`     
``` javascript
[
    {
        "id": 2,
        "title": "Stars",
        "description": "stars in the sky",
        "owner": {
            "id": 1,
            "username": "joel.miller",
            "name": "Joey",
            "surname": "Miller"
        },
        "tags": [
            {
                "id": 3,
                "tagname": "#oilpaint",
                "description": "oil painting",
                "created_at": "2022-05-11T22:08:48.709491Z",
                "updated_at": "2022-05-11T22:08:48.709491Z"
            }
        ],
        "artitem_image": "/media/Sky-Stars-Pattern-0.jpg"
    },
    {
        "id": 3,
        "title": "stars2",
        "description": "same thing",
        "owner": {
            "id": 4,
            "username": "vince",
            "name": "Vincent",
            "surname": "Van Gogh"
        },
        "tags": [
            {
                "id": 3,
                "tagname": "#oilpaint",
                "description": "oil painting",
                "created_at": "2022-05-11T22:08:48.709491Z",
                "updated_at": "2022-05-11T22:08:48.709491Z"
            }
        ],
        "artitem_image": "/media/artitem/Sky-Stars-Pattern-0.jpg"
    },
    {
        "id": 4,
        "title": "stars3",
        "description": "same",
        "owner": {
            "id": 3,
            "username": "hamdi.tanpınar",
            "name": "Ahmet Hamdi",
            "surname": "Tanpınar"
        },
        "tags": [
            {
                "id": 3,
                "tagname": "#oilpaint",
                "description": "oil painting",
                "created_at": "2022-05-11T22:08:48.709491Z",
                "updated_at": "2022-05-11T22:08:48.709491Z"
            }
        ],
        "artitem_image": "/media/artitem/Sky-Stars-Pattern-0_KeX7p27.jpg"
    }
]
```

**204:** "_NO_CONTENT_": This is the case when the tag exists but currently there are no ArtItems with the given tag.     
Example Response Body:
```javascript

    {
    "message": "Sorry, currently there are no art items tagged with the given tag. Perhaps try get all art items API to see what art items are available."
}

```


**404:** "_NOT FOUND_": This is the case when the tag does not even exist in the database.   
Example Response Body:
```javascript
{
    "message": "Sorry, the given tag does not exist. Perhaps try get all tags API to see what tags are available."
}
```



## Search by tag keyword
```GET api/v1/searchbytagkeyword/<str:tag>```

* **Author:** _Furkan Keskin_ **&&** _Karahan Sarıtaş_
* **Definition:** _Allows finding an art item collection by making similar searches to existing tags without needing to know the full tag name. **Similar** means that the original tag name contains the user entered string. It is case insensitive._ 

* **Parameters**

 |  **Parameter**  | **Description** |  **Parameter Type** | **Data Type** | 
 |  :----:        |  :----:   |  :----: | :----: |  
 |  tag_keyword |  User entered string(a keyword for a tag) to access a collection of art items  |  Path | String |

* **Responses:** 

**200:** "_OK_": A search using a keyword for an existing tag found related art items. <br>
Example Response Body: (_tag_keyword = "oil"_) 
```javascript
[
    {
        "id": 2,
        "title": "Stars",
        "description": "stars in the sky",
        "owner": {
            "id": 1,
            "username": "joel.miller",
            "name": "Joey",
            "surname": "Miller"
        },
        "tags": [
            {
                "id": 3,
                "tagname": "#oilpaint",
                "description": "oil painting",
                "created_at": "2022-05-11T22:08:48.709491Z",
                "updated_at": "2022-05-11T22:08:48.709491Z"
            }
        ],
        "artitem_image": "/media/Sky-Stars-Pattern-0.jpg"
    },
    {
        "id": 15,
        "title": "bojack",
        "description": "horseman",
        "owner": {
            "id": 1,
            "username": "joel.miller",
            "name": "Joey",
            "surname": "Miller"
        },
        "tags": [
            {
                "id": 1,
                "tagname": "Marine Art",
                "description": "A form of figurative art that portrays or draws its main inspiration from the sea.",
                "created_at": "2022-05-11T13:14:47.404940Z",
                "updated_at": "2022-05-11T13:14:47.404940Z"
            },
            {
                "id": 3,
                "tagname": "#oilpaint",
                "description": "oil painting",
                "created_at": "2022-05-11T22:08:48.709491Z",
                "updated_at": "2022-05-11T22:08:48.709491Z"
            }
        ],
        "artitem_image": "/media/artitem/decode_vtcCTRt.png"
    }
]
```

**204:** "_NO_CONTENT_": The tag keyword the user searched for was able to find some tags, but these tags are not associated with any art item. <br>
Example Response Body:
```javascript
[
    "Not Found:",
    "There is no art item associated with the tag you are looking for."
]
```


**404:** "_NOT FOUND_": The keyword could not be associated with any tag in the database. <br>
Example Response Body:
```javascript
[
    "Not Found:",
    "No such tag exists."
]
```


## List all tags
```GET api/v1/tags```

* **Author:** _Sena Mumcu_
* **Definition:** _Allows user to list all of the tags existing in the system._

* **Parameters**

_no parameters_

* **Responses:** 

**200:** "_OK_": Returns a list of tags. <br>
Example Response Body:  
```javascript
[
    {
        "id": 1,
        "tagname": "#oilpainting",
        "description": "oil painting",
        "created_at": "2022-05-11T22:08:48.709491Z",
        "updated_at": "2022-05-11T22:08:48.709491Z"
    },
    {
        "id": 1,
        "tagname": "#oilpainting",
        "description": "oil painting",
        "created_at": "2022-05-11T22:08:48.709491Z",
        "updated_at": "2022-05-11T22:08:48.709491Z"
    },
    
]
```

## Create a new tah
```POST api/v1/tags```

* **Author:** _Sena Mumcu_
* **Definition:** _Allows users to create a new tag by providing its tagname and description._

* **Parameters**

_no parameters_

* **Responses:** 

**201:** _CREATED_": Adds a new tag to the system and displays its information. <br>
Example Response Body:  
```javascript
[
    {
        "id": 2,
        "tagname": "#watercolor",
        "description": "water color",
        "created_at": "2022-05-11T22:08:48.709491Z",
        "updated_at": "2022-05-11T22:08:48.709491Z"
    }
]
```

## Delete tag by id
```DELETE api/v1/tags/<int:id>```

* **Author:** _Sena Mumcu_
* **Definition:** _Allows user to delete an existing tag by providing its id._

* **Parameters**
|  **Parameter**  | **Description** |  **Parameter Type** | **Data Type** | 
 |  :----:        |  :----:   |  :----: | :----: |  
 |  tag_id |  User entered id to delete a tag with the given id |  Path | Integer |


* **Responses:** 

**204:** "_NO_CONTENT_": Returns a list of tags. <br>
Example Response Body:  
```javascript
[
    {
        "id": 1,
        "tagname": "#oilpainting",
        "description": "oil painting",
        "created_at": "2022-05-11T22:08:48.709491Z",
        "updated_at": "2022-05-11T22:08:48.709491Z"
    },
    {
        "id": 1,
        "tagname": "#oilpainting",
        "description": "oil painting",
        "created_at": "2022-05-11T22:08:48.709491Z",
        "updated_at": "2022-05-11T22:08:48.709491Z"
    },
    
]
```


# External APIs
## Episodes Endpoint
 ```GET api/v1/episodes/<str:series>```  

* **Author:** _Karahan Sarıtaş_
* **Definition:** _Return some information about the provided TV Series and list all episodes._ 

Example Response Body: 
```{
    "name": "Defending Jacob",
    "language": "English",
    "genre": [
        "Drama",
        "Thriller",
        "Legal"
    ],
    "description": "<p><b>Defending Jacob</b> unfolds around a shocking crime that rocks a small Massachusetts town and one family in particular, forcing an assistant district attorney to choose between his sworn duty to uphold justice and his unconditional love for his son.</p>",
    "rating": 7.8,
    "number of seasons": 1,
    "episodes": [
        {
            "name": "Pilot",
            "season": 1,
            "rating": 7.8,
            "summary": "<p>Assistant District Attorney Andy Barber is assigned as the lead prosecutor in the case of his son's murdered classmate.</p>"
        },
        {
            "name": "Everything Is Cool",
            "season": 1,
            "rating": 8.2,
            "summary": "<p>When new evidence is discovered, Andy is taken off the case.</p>"
        },
        {
            "name": "Poker Faces",
            "season": 1,
            "rating": 8.2,
            "summary": "<p>Andy admits a family secret to Laurie before it becomes public.</p>"
        },
        {
            "name": "Damage Control",
            "season": 1,
            "rating": 8.1,
            "summary": "<p>Andy takes matters into his own hands. Laurie is wounded by a misleading act of kindness.</p>"
        },
        {
            "name": "Visitors",
            "season": 1,
            "rating": 8.1,
            "summary": "<p>Andy visits his father, and learns some troubling information from Jacob's friends Derek and Sarah.</p>"
        },
        {
            "name": "Wishful Thinking",
            "season": 1,
            "rating": 8,
            "summary": "<p>Andy and Klein explore two last-ditch efforts to prove Jacob's innocence.</p>"
        },
        {
            "name": "Job",
            "season": 1,
            "rating": 8.3,
            "summary": "<p>As the trial begins, Jacob's fate hangs in the balance.</p>"
        },
        {
            "name": "After",
            "season": 1,
            "rating": 7.7,
            "summary": "<p>The trial comes to an end, but with unexpected consequences.</p>"
        }
    ]
}
```
* **Parameters**

 |  **Parameter**  | **Description** |  **Parameter Type** | **Data Type** | 
 |  :----:        |  :----:   |  :----: | :----: |  
 |  series|   Name of the TV series |  Path | String |
 
* **Responses:** <br>
We have to check internal server error this time since we can't be sure that [tvmaze/api](https://www.tvmaze.com/api) will always be working.<br>
**200:** "OK" <br>
Search is successful, list of json objects are returned as above. <br>
**404:** "status": "TV Series with the specified name cannot be found." <br>
**503:** "status": "An internal server error has occurred in the system. Please try again." <br>
_I prefer returning a 503 => 'Service Unavailable' response since our service will be unavailable until the 3rd party API works._


## Questions Endpoint
```GET api/v1/questions/<str:tag>```

* **Author:** _Elif Bayraktar_ 
* **Definition:** _Uses stackexchange API to get all of the unanswered questions from stackexchange, then selects the ones with 0 answer count. After that returns the titles, links and tags of the questions with the given tag. There is also an option to select all unanswered questions, by typing **all** as the tag._ 

* **Parameters**

 |  **Parameter**  | **Description** |  **Parameter Type** | **Data Type** | 
 |  :----:        |  :----:   |  :----: | :----: |  
 |  tag |  Takes the **name** of the tag from the user.  |  Path | String |

* **Responses:** 
**200:** "_OK_": This is the case when unanswered questions with the given tag exist.   
Example Response Body (_tag = "all"_):   
```javascript
{
    "allquestions": [
        {
            "title": "Python search a specific text file in multiple subdirectories for a specific string &amp; then replace another string within same file with found string",
            "link": "https://stackoverflow.com/questions/72318970/python-search-a-specific-text-file-in-multiple-subdirectories-for-a-specific-str",
            "tags": [
                "python",
                "string",
                "search"
            ]
        },
        {
            "title": "How to align the 0s of two y-axes on chart.js",
            "link": "https://stackoverflow.com/questions/72318907/how-to-align-the-0s-of-two-y-axes-on-chart-js",
            "tags": [
                "javascript",
                "charts",
                "module"
            ]
        },
        {
            "title": "How to export the configuration of webpack.config.js` using pure ESM?",
            "link": "https://stackoverflow.com/questions/72318969/how-to-export-the-configuration-of-webpack-config-js-using-pure-esm",
            "tags": [
                "node.js",
                "es6-modules",
                "webpack.config.js"
            ]
        },
        {
            "title": "How do I find the command causing a replication error in MySQL",
            "link": "https://stackoverflow.com/questions/72318967/how-do-i-find-the-command-causing-a-replication-error-in-mysql",
            "tags": [
                "mysql",
                "database-replication"
            ]
        },
        {
            "title": "Chainlink newbie doubts",
            "link": "https://stackoverflow.com/questions/72318627/chainlink-newbie-doubts",
            "tags": [
                "model",
                "ethereum",
                "solidity",
                "chainlink"
            ]
        },
        {
            "title": "Nextjs getStaticProps passes undefined to page",
            "link": "https://stackoverflow.com/questions/72318966/nextjs-getstaticprops-passes-undefined-to-page",
            "tags": [
                "javascript",
                "reactjs",
                "typescript",
                "next.js"
            ]
        },
        {
            "title": "Input 0 of layer &quot;sequential&quot; is incompatible with the layer: expected shape=(None, 223460, 5), found shape=(64, 5)",
            "link": "https://stackoverflow.com/questions/72318964/input-0-of-layer-sequential-is-incompatible-with-the-layer-expected-shape-no",
            "tags": [
                "python",
                "tensorflow",
                "deep-learning",
                "classification",
                "sigmoid"
            ]
        },
        {
            "title": "Can we recreate pdb$seed in Oracle database 19c",
            "link": "https://stackoverflow.com/questions/72318677/can-we-recreate-pdbseed-in-oracle-database-19c",
            "tags": [
                "oracle",
                "multi-tenant",
                "database-administration",
                "oracle19c"
            ]
        },
        {
            "title": "How to retain the tag or accessibility in pdf using Itext",
            "link": "https://stackoverflow.com/questions/72318962/how-to-retain-the-tag-or-accessibility-in-pdf-using-itext",
            "tags": [
                "java",
                "itext",
                "underscore-java"
            ]
        },
        {
            "title": "How to Convert postgres query to mongo query",
            "link": "https://stackoverflow.com/questions/72316626/how-to-convert-postgres-query-to-mongo-query",
            "tags": [
                "mongodb",
                "postgresql",
                "aggregation-framework"
            ]
        },
        {
            "title": "How i can stop an array from repeating an index in java?",
            "link": "https://stackoverflow.com/questions/72318960/how-i-can-stop-an-array-from-repeating-an-index-in-java",
            "tags": [
                "java",
                "algorithm",
                "data-structures"
            ]
        },
        {
            "title": "Unable to received notification in device notification section in android",
            "link": "https://stackoverflow.com/questions/72318959/unable-to-received-notification-in-device-notification-section-in-android",
            "tags": [
                "android"
            ]
        },
        {
            "title": "Problem with a string from an API, which contains Unicode-Characters?",
            "link": "https://stackoverflow.com/questions/72318948/problem-with-a-string-from-an-api-which-contains-unicode-characters",
            "tags": [
                "javascript",
                "reactjs"
            ]
        },
        {
            "title": "No access to existing Heroku account",
            "link": "https://stackoverflow.com/questions/72318958/no-access-to-existing-heroku-account",
            "tags": [
                "heroku"
            ]
        },
        {
            "title": "How can I create html css table like this excel table",
            "link": "https://stackoverflow.com/questions/72318905/how-can-i-create-html-css-table-like-this-excel-table",
            "tags": [
                "html",
                "css",
                "twitter-bootstrap"
            ]
        },
        {
            "title": "Why do an error accour in the following group statement?",
            "link": "https://stackoverflow.com/questions/72318928/why-do-an-error-accour-in-the-following-group-statement",
            "tags": [
                "sql",
                "date",
                "case",
                "group"
            ]
        },
        {
            "title": "How to assign a user to a model in my database",
            "link": "https://stackoverflow.com/questions/72318957/how-to-assign-a-user-to-a-model-in-my-database",
            "tags": [
                "python",
                "django",
                "database",
                "class",
                "model"
            ]
        },
        {
            "title": "Make Calendar Input Boostrap 4",
            "link": "https://stackoverflow.com/questions/72318956/make-calendar-input-boostrap-4",
            "tags": [
                "date",
                "bootstrap-4",
                "jquery-ui-datepicker"
            ]
        },
        {
            "title": "How to migrate from Lotus Notes to Office 365?",
            "link": "https://stackoverflow.com/questions/72318937/how-to-migrate-from-lotus-notes-to-office-365",
            "tags": [
                "migration",
                "office365",
                "lotus-notes"
            ]
        },
        {
            "title": "I&#39;m trying to pass an ArrayList&lt;CustomObject&gt; into a fragment activity&gt; in Kotlin. How would I do that?",
            "link": "https://stackoverflow.com/questions/72318824/im-trying-to-pass-an-arraylistcustomobject-into-a-fragment-activity-in-kotli",
            "tags": [
                "android",
                "kotlin",
                "android-fragments"
            ]
        }
    ]
}
```

**404:** "_NOT FOUND_": This is the case when no unanswered questions with the given tag exist.   
Example Response Body (_tag = "all"_):
```javascript
{
    "message": "Sorry there are no unanswered questions at the moment, please try again later."
}
```

Example Response Body (_tag = "python"_):  
**200:** "_OK_": This is the case when unanswered questions with the given tag exist.  
```javascript
{
    "allquestions": [
        {
            "title": "Python script to take date from the command prompt and enter into excel worksheet",
            "link": "https://stackoverflow.com/questions/72308144/python-script-to-take-date-from-the-command-prompt-and-enter-into-excel-workshee",
            "tags": [
                "python",
                "excel"
            ]
        },
        {
            "title": "Why i get KeyError: &#39;TIME&#39; running this code. This error i got when tried fasten graph with slider",
            "link": "https://stackoverflow.com/questions/72318983/why-i-get-keyerror-time-running-this-code-this-error-i-got-when-tried-fasten",
            "tags": [
                "python",
                "pandas",
                "plotly-dash"
            ]
        }
    ]
}
```
**404:** "_NOT FOUND_": This is the case when no unanswered questions with the given tag exist.   
Example Response Body (_tag = "python"_):
```javascript
{
    "message": "Sorry there are no unanswered questions with the given tag at the moment, please try again later."
}
```



# Follow Endpoints
## Follow a user

 ```POST api/v1/follow_user/```  
* **Author:** _Serdar Akol_ 
* **Definition:** _Follow a user with the given information who follows whom, their user ids_ 
* **Parameters:**  

|  **Parameter**  | **Description** |  **Parameter Type** | **Data Type** | 
|  :----:        |  :----:   |  :----: | :----: |   
| _from_user_ |   _Id of the user who wants to follow_  | Body | integer |
| _to_user_ | _Id of the user who would be followed_ |  Body | integer |


* **Responses:** 

**200:** "_OK_" <br>
Example:
```
{
    "from_user": 1,
    "to_user": 4
}
```

Example Response Body: 

```
{
    "id": 3,
    "from_user": 1,
    "to_user": 4,
    "created_at": "2022-05-20T12:22:05.887167Z"
}
```

## List followers of a user
 ```GET api/v1/get_followers/<int:id>```  
* **Author:** _Serdar Akol_ 
* **Definition:** _List followers of a user with their user_id_ 
* **Parameters:**  

|  **Parameter**  | **Description** |  **Parameter Type** | **Data Type** | 
|  :----:        |  :----:   |  :----: | :----: |   
| _id_ |   _Id of the user whose followers will be listed_  | path | integer |

* **Responses:** 

**200:** "_OK_" <br>
Example: ```GET api/v1/get_followers/4``` : _**followers of the user with id 4 are 1,2 and 7**_

Example Response Body: 

```
[
    {
        "id": 1,
        "username": "joel.miller",
        "name": "Joey",
        "surname": "Miller",
        "follower": [
            {
                "id": 4,
                "username": "vince",
                "name": "Vincent",
                "surname": "Van Gogh"
            }
        ],
        "following": [
            {
                "id": 2,
                "username": "Ivan.Aivazovsky",
                "name": "Ivan",
                "surname": "Aivazovsky"
            },
            {
                "id": 4,
                "username": "vince",
                "name": "Vincent",
                "surname": "Van Gogh"
            }
        ],
        "email": "joeyyyyy@hotmail.com",
        "profile_image": "/media/avatar/None_thumb-114074.jpg",
        "created_at": "2022-05-11T13:13:22.704185Z",
        "updated_at": "2022-05-17T01:03:34.943100Z"
    },
    {
        "id": 2,
        "username": "Ivan.Aivazovsky",
        "name": "Ivan",
        "surname": "Aivazovsky",
        "follower": [
            {
                "id": 1,
                "username": "joel.miller",
                "name": "Joey",
                "surname": "Miller"
            }
        ],
        "following": [
            {
                "id": 4,
                "username": "vince",
                "name": "Vincent",
                "surname": "Van Gogh"
            }
        ],
        "email": "ivan@marine.com",
        "profile_image": "/media/avatar/None_WhatsApp_Image_2022-02-21_at_16.29.36.jpeg",
        "created_at": "2022-05-11T13:14:14.715533Z",
        "updated_at": "2022-05-11T13:14:14.716570Z"
    },
    {
        "id": 7,
        "username": "Deneme",
        "name": "Burak",
        "surname": "Yılmaz",
        "follower": [],
        "following": [
            {
                "id": 4,
                "username": "vince",
                "name": "Vincent",
                "surname": "Van Gogh"
            }
        ],
        "email": "burak@example.com",
        "profile_image": "/media/avatar/profiledef.png",
        "created_at": "2022-05-17T01:00:47.530827Z",
        "updated_at": "2022-05-17T01:00:47.530827Z"
    }
]
```

## List followings of a user

 ```GET api/v1/get_followings/<int:id>```  
* **Author:** _Serdar Akol_ 
* **Definition:** _List followings of a user with their user_id_ 
* **Parameters:**  

|  **Parameter**  | **Description** |  **Parameter Type** | **Data Type** | 
|  :----:        |  :----:   |  :----: | :----: |   
| _id_ |   _Id of the user whose followings will be listed_  | path | integer |

* **Responses:** 

**200:** "_OK_" <br>
Example: ```GET api/v1/get_followings/1``` : _**followers of the user with id 1 are 2 and 4**_

Example Response Body: 

```
[
    {
        "id": 2,
        "username": "Ivan.Aivazovsky",
        "name": "Ivan",
        "surname": "Aivazovsky",
        "follower": [
            {
                "id": 1,
                "username": "joel.miller",
                "name": "Joey",
                "surname": "Miller"
            }
        ],
        "following": [
            {
                "id": 4,
                "username": "vince",
                "name": "Vincent",
                "surname": "Van Gogh"
            }
        ],
        "email": "ivan@marine.com",
        "profile_image": "/media/avatar/None_WhatsApp_Image_2022-02-21_at_16.29.36.jpeg",
        "created_at": "2022-05-11T13:14:14.715533Z",
        "updated_at": "2022-05-11T13:14:14.716570Z"
    },
    {
        "id": 4,
        "username": "vince",
        "name": "Vincent",
        "surname": "Van Gogh",
        "follower": [
            {
                "id": 1,
                "username": "joel.miller",
                "name": "Joey",
                "surname": "Miller"
            },
            {
                "id": 2,
                "username": "Ivan.Aivazovsky",
                "name": "Ivan",
                "surname": "Aivazovsky"
            },
            {
                "id": 7,
                "username": "Deneme",
                "name": "Burak",
                "surname": "Yılmaz"
            }
        ],
        "following": [
            {
                "id": 1,
                "username": "joel.miller",
                "name": "Joey",
                "surname": "Miller"
            }
        ],
        "email": "vincent@gmail.com",
        "profile_image": null,
        "created_at": "2022-05-11T22:17:09.448355Z",
        "updated_at": "2022-05-11T22:18:15.740086Z"
    }
]
```