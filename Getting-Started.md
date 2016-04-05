# External nodes
## How to Connect
### Step 1: 
Get an account from us :)
### Step 2: 
`````
    curl -X POST http://murmuring-lowlands-80126.herokuapp.com/api/api-token-auth/ -d username=admin -d password=admin
`````
_**OR**_ 
`````
    curl -X POST -H "Content-Type: application/json" -d '{"username":"admin","password":"abc123"}' http://murmuring-lowlands-80126.herokuapp.com/api/api-token-auth/
`````
### Step 3:
`````
    curl -H "Authorization: JWT <your_token>" http://murmuring-lowlands-80126.herokuapp.com/api/...
`````