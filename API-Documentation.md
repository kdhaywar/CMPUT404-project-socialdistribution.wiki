#api/users			
+ GET: List of Users, Paginated
`      {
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
      }`
+ POST: Add a User
`      {
    "username": "",
    "email": "",
    "is_staff": false
}`

#api/users/{\#}			
+ GET: User Instance Details
`{
    "url": "",
    "username": "",
    "email": "",
    "is_staff": _
}` 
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

+ POST: Edit Post Details

#api/posts/{id}/comments	
+ GET: View Post's comments

+ POST: Add a comment		

#api/friends/{id}/		
+ GET: Friends of a User

+ POST: Edit Friends of a User

#api/author/posts/		
+ GET: View Posts visible to User
