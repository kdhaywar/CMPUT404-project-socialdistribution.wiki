#api/users			
+ GET: List of Users, Paginated
`      {
          "count": 1,
          "next": null,
          "previous": null,
          "results": [
              {
                  "url": "http://127.0.0.1:8000/api/users/1/",
                  "username": "alain",
                  "email": "",
                  "is_staff": true
              }
          ]
      }`
+ POST: Add a User

#api/users/{\#}			
+ GET: User Instance Details

+ POST: Edit User Information

+ DELETE: Remove a User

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
