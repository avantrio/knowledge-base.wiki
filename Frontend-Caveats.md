
# Trailing slashes in URLS

When you are integrating APIs always make sure that the trailing slash is there.

ex:

`GET /users/<user_id> <-- Wrong``GET /users/<user_id>/ <-- Right`

our backends are done to expect the trailing slash and when it's not there backend gives a 301 to redirect to the endpoint with the slash which completely breaks down safari.