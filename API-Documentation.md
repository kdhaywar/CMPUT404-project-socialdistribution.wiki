#api/users			
+ GET: List of Users, Paginated
``
    {
        "count": _,
        "next": null,
        "previous": null,
        "results": [
              {
                  "url": "____",
                  "username": "____",
                  "email": "",
                  "is_staff": ____
              }
          ]
      }
``
+ POST: Add a User
``
      {
    "username": "",
    "email": "",
    "is_staff": false
}
``

#api/users/{\#}			
+ GET: User Instance Details
``
    {
        "url": "",
        "username": "",
        "email": "",
        "is_staff": _
    }
`` 
+ POST: Edit User Information
`{
    "url": "http://127.0.0.1:8000/api/users/1/",
    "username": "alain",
    "email": "",
    "is_staff": true
}` 
+ DELETE: Remove a User

#api/api-token-auth/		
+ POST: Submit a User to Generate a new Token
`{
    "username": "",
    "password": ""
}`

#api/author/posts/		
+ GET: Users' Posts List
`{
    "count": _,
    "next": null,
    "previous": null,
    "results": [
        {
            "title": "",
            "source": "",
            "origin": "",
            "description": "",
            "contentType": "text/plain",
            "content": "",
            "author": {
                "id": "",
                "host": "",
                "displayName": "",
                "url": "",
                "github": ""
            },
            "categories": [
                "web",
                "tutorial"
            ],
            "count": 0,
            "size": 5,
            "next": null,
            "comments": [],
            "published": "",
            "id": "",
            "visibility": "",
            "query": "posts"
        }
    ]
}`

#api/author/{uuid}/posts	
+ GET: Posts by author's ID, where visible to current user
`{
    "count": _,
    "next": null,
    "previous": null,
    "results": [
        {
            "title": "",
            "source": "",
            "origin": "",
            "description": "",
            "contentType": "text/plain",
            "content": "",
            "author": {
                "id": "",
                "host": "",
                "displayName": "",
                "url": "",
                "github": ""
            },
            "categories": [
                "web",
                "tutorial"
            ],
            "count": 0,
            "size": 5,
            "next": null,
            "comments": [],
            "published": "",
            "id": "",
            "visibility": "",
            "query": "posts"
        }
    ]
}`

#api/posts/			
+ GET: List of all Public Posts				
`{
    "count": _,
    "next": null,
    "previous": null,
    "results": [
        {
            "title": "",
            "source": "",
            "origin": "",
            "description": "",
            "contentType": "text/plain",
            "content": "",
            "author": {
                "id": "",
                "host": "",
                "displayName": "",
                "url": "",
                "github": ""
            },
            "categories": [
                "web",
                "tutorial"
            ],
            "count": 0,
            "size": 5,
            "next": null,
            "comments": [],
            "published": "",
            "id": "",
            "visibility": "",
            "query": "posts"
        }
    ]
}` 
+ POST: Publish a new Post

#api/posts/{id}/			
+ GET: View Post Details
`{ "title": "local post", "source": "", "origin": "", "description": "", "contentType": "text/plain", "content": "this is local", "author": { "id": "b8ad84b6-c6c7-4779-9a9f-86e60128b0b4", "host": "", "displayName": "", "url": "", "github": "" }, "categories": [ "web", "tutorial" ], "count": 1, "size": 5, "next": null, "comments": [ { "author": { "id": "b8ad84b6-c6c7-4779-9a9f-86e60128b0b4", "host": "", "displayName": "", "url": "", "github": "" }, "comment": "asdaSD", "contentType": "text/plain", "published": "2016-03-22T15:11:09.942774Z", "id": "304ebfee-fa17-44a5-bf7f-331a698f41c8" } ], "published": "2016-03-22T15:09:10.085428Z", "id": "4892c388-323b-4e08-af7d-8c072990a9fe", "visibility": "PUBLIC", "query": "posts" }` 

+ POST: Edit Post Details
`{ "title": "local post", "source": "", "origin": "", "description": "", "contentType": "text/plain", "content": "this is local", "author": { "id": "b8ad84b6-c6c7-4779-9a9f-86e60128b0b4", "host": "", "displayName": "", "url": "", "github": "" }, "categories": [ "web", "tutorial" ], "count": 1, "size": 5, "next": null, "comments": [ { "author": { "id": "b8ad84b6-c6c7-4779-9a9f-86e60128b0b4", "host": "", "displayName": "", "url": "", "github": "" }, "comment": "asdaSD", "contentType": "text/plain", "published": "2016-03-22T15:11:09.942774Z", "id": "304ebfee-fa17-44a5-bf7f-331a698f41c8" } ], "published": "2016-03-22T15:09:10.085428Z", "id": "4892c388-323b-4e08-af7d-8c072990a9fe", "visibility": "PUBLIC", "query": "posts" } { "count": 1, "next": null, "previous": null, "results": [ { "author": { "id": "b8ad84b6-c6c7-4779-9a9f-86e60128b0b4", "host": "", "displayName": "", "url": "", "github": "" }, "comment": "asdaSD", "contentType": "text/plain", "published": "2016-03-22T15:11:09.942774Z", "id": "304ebfee-fa17-44a5-bf7f-331a698f41c8" } ] }` 

#api/posts/{id}/comments	
+ GET: View Post's comments
`{ "title": "local post", "source": "", "origin": "", "description": "", "contentType": "text/plain", "content": "this is local", "author": { "id": "b8ad84b6-c6c7-4779-9a9f-86e60128b0b4", "host": "", "displayName": "", "url": "", "github": "" }, "categories": [ "web", "tutorial" ], "count": 1, "size": 5, "next": null, "comments": [ { "author": { "id": "b8ad84b6-c6c7-4779-9a9f-86e60128b0b4", "host": "", "displayName": "", "url": "", "github": "" }, "comment": "asdaSD", "contentType": "text/plain", "published": "2016-03-22T15:11:09.942774Z", "id": "304ebfee-fa17-44a5-bf7f-331a698f41c8" } ], "published": "2016-03-22T15:09:10.085428Z", "id": "4892c388-323b-4e08-af7d-8c072990a9fe", "visibility": "PUBLIC", "query": "posts" } { "comment": "", "contentType": null } { "query": "friends", "authors": [] }` 

+ POST: Add a comment	
`{ "media-type": "", "content": "" }`  	

#api/friends/{id}/		
+ GET: Friends of a User
`{
    "query": "friends",
    "authors": []
}` 

+ POST: Edit Friends of a User
`{raw content}` 