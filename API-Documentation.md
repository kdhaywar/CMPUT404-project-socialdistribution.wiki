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
``
+ DELETE: Remove a User
``

#api/api-token-auth/		
+ GET: Obtaining JSON Web Tokens

+ POST: Submit a User to Generate a new Token

#api/author/posts/		
+ GET: Users' Posts List

#api/author/{uuid}/posts	
+ GET: User (by uuid) Post List

#api/posts/			
+ GET: List of Public Posts				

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
