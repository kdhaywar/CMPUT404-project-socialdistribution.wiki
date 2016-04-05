#API SPECIFICATION
---
TODO
+ Document your service address, port, hostname, prefix(if used), and the username/password for HTTP Basic Auth(if used) in your README so that HTTP clients can connect to your API.

**Squanch** is hosted at [http://murmuring-lowlands-80126.herokuapp.com/](http://murmuring-lowlands-80126.herokuapp.com/). Users can freely register on the site, and API access is granted on an as-needed basis; **it's important you follow our API registration procedure. You can find out more [here](Getting-Started). Otherwise, you may get the following HTTP response:**
`````
HTTP 403 Forbidden
Allow: GET, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "detail": "Authentication credentials were not provided."
}
`````
---
The following API hooks are organized as follows:
+ Service URI
    + HTTP Request Type : Function Description 
    + Response JSON Return Values, if applicable 

##api/users
###GET: List of Users, Paginated
`````
	{
		"count": _, 
		"next": null, 
		"previous": null, 
		"results": [ 
			{ 
				"url": <url>,
				"username": <username>,
				"email": <email>,
				"is_staff": false
			}
			.
			.
			.
		]
	}
`````

### POST: Add a User
`````
	{
		"username": <username>,
		"email": <email>,
		"is_staff": false
	}
`````

##api/users/{\#}			
### GET: User Instance Details
`````
	{
		"url": <url>,
		"username": <username>,
		"email": <email>,
		"is_staff": false
	}
`````

### POST: Edit User Information
`````
	{
		"url": <url>,
		"username": <username>,
		"email": <email>,
		"is_staff": false
	}
`````
 
### DELETE: Remove a User
_Does not return a value_

##api/api-token-auth/		
### POST: Submit a User to Generate a new Token
`````
	{
		"username": <username>,
		"password": <password>
	}
`````

##api/author/posts/		
### GET: Users' Posts List
`````
	{
		"count": <#>,
		"next": null,
		"previous": null,
		"results": [
			{
				"title": <title>,
				"source": <source>,
				"origin": <origin>,
				"description": <desc>,
				"contentType": "text/plain",
				"content": <...>,
				"author": 
					{
						"id": <id>,
						"host": <host>,
						"displayName": <username>,
						"url": <url>,
						"github": <github acct.>
					},
				"categories": [
					"web",
					"tutorial"
				],
				"count": 0,
				"size": 5,
				"next": null,
				"comments": [
					"author": 
						{
							"id": <id>,
							"host": <host>,
							"displayName": <username>,
							"url": <url>,
							"github": <github acct.>
						},
					"comment": <content>, 
					"contentType": "text/plain",
					"published": <publish date>, 
					"id": <comment id> 
					.
					.
					.
				],
				"published": <publish date>,
				"id": <id>,
				"visibility": <'PUBLIC', 'PRIVATE'...>,
				"query": "posts"
			}
			.
			.
			.
		]
	}
`````

##api/author/{uuid}/posts	
### GET: Posts by author's ID, where visible to current user
`````
	{
		"count": _,
		"next": null,
		"previous": null,
		"results": [
			{
				"title": <title>,
				"source": <source>,
				"origin": <origin>,
				"description": <desc>,
				"contentType": "text/plain",
				"content": <...>,
				"author": 
					{
						"id": <id>,
						"host": <host>,
						"displayName": <username>,
						"url": <url>,
						"github": <github acct.>
					},
				"categories": [
					"web",
					"tutorial"
				],
				"count": 0,
				"size": 5,
				"next": null,
				"comments": [
					"author": 
						{
							"id": <id>,
							"host": <host>,
							"displayName": <username>,
							"url": <url>,
							"github": <github acct.>
						},
					"comment": <content>, 
					"contentType": "text/plain",
					"published": <publish date>, 
					"id": <comment id> 
					.
					.
					.
				],
				"published": <publish date>,
				"id": <id>,
				"visibility": <'PUBLIC', 'PRIVATE'...>,
				"query": "posts"
			}
			.
			.
			.
		]
	}`
`````

##api/posts/			
### GET: List of all Public Posts				
`````
	{
		"count": _,
		"next": null,
		"previous": null,
		"results": [
			{
				"title": <title>,
				"source": <source>,
				"origin": <origin>,
				"description": <desc>,
				"contentType": "text/plain",
				"content": <...>,
				"author": 
					{
						"id": <id>,
						"host": <host>,
						"displayName": <username>,
						"url": <url>,
						"github": <github acct.>
					},
				"categories": [
					"web",
					"tutorial"
				],
				"count": 0,
				"size": 5,
				"next": null,
				"comments": [
					"author": 
						{
							"id": <id>,
							"host": <host>,
							"displayName": <username>,
							"url": <url>,
							"github": <github acct.>
						},
					"comment": <content>, 
					"contentType": "text/plain",
					"published": <publish date>, 
					"id": <comment id> 
					.
					.
					.
				],
				"published": <publish date>,
				"id": <id>,
				"visibility": <'PUBLIC', 'PRIVATE'...>,
				"query": "posts"
			}
		]
	}
````` 
### POST: Publish a new Post

##api/posts/{id}/			
### GET: View Post Details
````` 
	{ 
		"title": <title>,
		"source": <source>,
		"origin": <origin>,
		"description": <desc>,
		"contentType": "text/plain",
		"content": <...>,
		"author": 
			{
				"id": <id>,
				"host": <host>,
				"displayName": <username>,
				"url": <url>,
				"github": <github acct.>
			},
		"categories": [ "web", 
		"tutorial" ], 
		"count": 1, 
		"size": 5, 
		"next": null, 
		"comments": [
			"author": 
				{
					"id": <id>,
					"host": <host>,
					"displayName": <username>,
					"url": <url>,
					"github": <github acct.>
				},
			"comment": <content>, 
			"contentType": "text/plain",
			"published": <publish date>, 
			"id": <comment id> 
			.
			.
			.
		],
		"published": <published date>, 
		"id": <post id>, 
		"visibility": <'PUBLIC', 'PRIVATE'...>, 
		"query": "posts" 
	}
````` 

### POST: Edit Post Details
`````
	{ 
		"title": <title>,
		"source": <source>,
		"origin": <origin>,
		"description": <desc>,
		"contentType": "text/plain",
		"content": <...>,
		"author": 
			{
				"id": <id>,
				"host": <host>,
				"displayName": <username>,
				"url": <url>,
				"github": <github acct.>
			},
		"categories": [ "web", 
		"tutorial" ], 
		"count": 1, 
		"size": 5, 
		"next": null, 
		"comments": [
			"author": 
				{
					"id": <id>,
					"host": <host>,
					"displayName": <username>,
					"url": <url>,
					"github": <github acct.>
				},
			"comment": <content>, 
			"contentType": "text/plain",
			"published": <publish date>, 
			"id": <comment id> 
			.
			.
			.
		],
		"published": <published date>, 
		"id": <post id>, 
		"visibility": <'PUBLIC', 'PRIVATE'...>, 
		"query": "posts" 
	}
	
	{ 
		"count": 1, 
		"next": null, 
		"previous": null, 
		"results": [ 
			"author": 
				{
					"id": <id>,
					"host": <host>,
					"displayName": <username>,
					"url": <url>,
					"github": <github acct.>
				},
			"comment": <content>, 
			"contentType": "text/plain",
			"published": <publish date>, 
			"id": <comment id> 
			.
			.
			.

		 ] 
	}
`````

##api/posts/{id}/comments	
### GET: View Post's comments
`````
	{ 
		"title": <title>,
		"source": <source>,
		"origin": <origin>,
		"description": <desc>,
		"contentType": "text/plain",
		"content": <...>,
		"author": 
			{
				"id": <id>,
				"host": <host>,
				"displayName": <username>,
				"url": <url>,
				"github": <github acct.>
			},
		"categories": [
			"web",
			"tutorial"
		],
		"count": 0,
		"size": 5,
		"next": null,
		"comments": [
			"author": 
				{
					"id": <id>,
					"host": <host>,
					"displayName": <username>,
					"url": <url>,
					"github": <github acct.>
				},
			"comment": <content>, 
			"contentType": "text/plain",
			"published": <publish date>, 
			"id": <comment id> 
			.
			.
			.
		], 
		"published": "2016-03-22T15:09:10.085428Z", 
		"id": "4892c388-323b-4e08-af7d-8c072990a9fe", 
		"visibility": "PUBLIC", 
		"query": "posts" 
	} 
	
	{ 
		"comment": <comment>, 
		"contentType": "text/plain" 
	} 
`````

### POST: Add a comment	
`````
	{ 
		"media-type": "", 
		"content": "" 
	}
`````

##api/friends/{id}/		
### GET: Friends of a User
`````
	{
		"query": "friends",
		"authors": [
			{
				"id": <id>,
				"host": <host>,
				"displayName": <username>,
				"url": <url>,
				"github": <github acct.>
			},
			.
			.
			.
		]
	}
````` 

### POST: Edit Friends of a User
`{raw content}` 