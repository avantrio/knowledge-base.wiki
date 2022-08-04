# React Training
[wip]

# React Developer Reference

## Usage of `useEffect`

1. `useEffect` is for side effects. Try to keep main business logic flow out of it as much as possible.
2. Usually you’ll want to declare functions needed by an effect inside of it. There are few alternatives as well. check the reference. [ref](https://reactjs.org/docs/hooks-faq.html#is-it-safe-to-omit-functions-from-the-list-of-dependencies)


# Gotchas

## Trailing Slashes in URLs

When you are integrating APIs always make sure that the trailing slash is there.

ex:  
`GET /users/<user_id> <-- Wrong`  
`GET /users/<user_id>/ <-- Right`

Our backends expect the trailing slash and when it's not there the backend returns a 301 to redirect to the endpoint with the slash which completely breaks down safari.