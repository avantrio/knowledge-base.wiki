# React Training
[wip]

# React Developer Reference
[wip]


# Gotchas

## Trailing Slashes in URLs

When you are integrating APIs always make sure that the trailing slash is there.

ex:  
`GET /users/<user_id> <-- Wrong`  
`GET /users/<user_id>/ <-- Right`

Our backends expect the trailing slash and when it's not there the backend returns a 301 to redirect to the endpoint with the slash which completely breaks down safari.