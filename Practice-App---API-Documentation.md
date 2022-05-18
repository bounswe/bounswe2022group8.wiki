This page contains list of pages and API documentation of our practice-app in CMPE352. We built an API named practice-app and we build also a web application that uses functions of the API. Both frontend and the RESTful API are served on the Amazon Web Services.

It can be accessed on ... (fill here after deployment)
 
Path for the API is .../api/v1/  (fill here after deployment)

# Contents 
* [Art Item Endpoints]()
  * [endpoints]()
  * [here]()
* [User Endpoints]()
  * [here]()
  * [as]()
  * [well]()
* [Comment Endpoints]()
  * [some]()
  * [more]()
* [Tag Endpoints]()
* [Follow Endpoints]()
* [...]()


# Art Item Endpoints
## name of the endpoint (e.g. Get Art Items)
 ```GET api/v1/artitems```  
* **Author:** _your name_ 
* **Definition:** _a brief definition (e.g Returns all of the art items)_ 
* **Parameters:**  

| Parameter |  Description |  
|  :----:  |  :----:   | 
| _name of the parameter used in the code_ |   _Description of the parameter_  |  


> **Note:** If there is no parameter do not create the table. <br>
> **Question:** Should we add data types (Integer, String , List etc.) of the parameters??



* **Responses:** 

**200:** "_Response message here_" <br>
Example Response Body: (_we should use pretty minimal examples even this one looks huge_)
```javascript
[
    {
        "id": 1,
        "title": "Between the Waves. Edited.",
        "description": "Somewhere in between.",
        "owner": 2,
        "tags": [
            1,
            3
        ],
        "artitem_image": "/media/artitem/None_among_the_waves.jpg"
    },
    {
        "id": 2,
        "title": "Stars",
        "description": "stars in the sky",
        "owner": 1,
        "tags": [
            3
        ],
        "artitem_image": "/media/Sky-Stars-Pattern-0.jpg"
    },
    {
        "id": 3,
        "title": "stars2",
        "description": "same thing",
        "owner": 4,
        "tags": [
            3
        ],
        "artitem_image": "/media/artitem/Sky-Stars-Pattern-0.jpg"
    },
    {
        "id": 4,
        "title": "stars3",
        "description": "same",
        "owner": 3,
        "tags": [
            3
        ],
        "artitem_image": "/media/artitem/Sky-Stars-Pattern-0_KeX7p27.jpg"
    },
    {
        "id": 5,
        "title": "randomart",
        "description": "blah blah",
        "owner": 4,
        "tags": [
            3
        ],
        "artitem_image": "/media/artitem/defaultart.jpg"
    }
]
```

**400:** "_Response message here_" <br>
Example Response Body:
```javascript
{
              "error": "bla bla bla bla"
}
```


## name of another endpoint
...





