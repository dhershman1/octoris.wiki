When you require octoris it returns back an object you can use, this object looks like so:

```js
{
  listen,
  methods,
  response,
  router,
  utils,
  middleware
}
```

## router

**type**: `Object`

The router contains all the tools needed to build out your routing for the server, you can get more in depth review of the [router API here](https://github.com/dhershman1/octoris/wiki/Router-API)

### Example

```js
const { router } = require('octoris')

const home = router.route([router.fixed('/')], [])
```

## response

**type**: `Object`

The response is an object containing different kinds of responses you can use to send back data to your pages, you can look at the [response API here](https://github.com/dhershman1/octoris/wiki/Response-API)

### Example

```js
const { response } = require('octoris')

function handler () {
  return new Promise(resolve => resolve(response.send(200, 'Hello Home!')))
}
```

## methods

**type**: `Object`

methods is an object of different http methods you can use to setup routes. You can view the different [methods here]()

### Example

```js
const { methods, router } = require('octoris')

const home = router.route([router.fixed('/')], [
  methods.GET(homeHandler)
])

```

## listen

**type**: `Function`

listen is the main function you use to start your server with octoris, it takes in all the options that the `http` module `server.listen` accepts you can check those [here](https://nodejs.org/dist/latest-v12.x/docs/api/net.html#net_server_listen_options_callback)

The only **required** option is a port you want the server to listen on.

### Arguments

`options`: `Object` - [server.listen options](https://nodejs.org/dist/latest-v12.x/docs/api/net.html#net_server_listen_options_callback)
`routes`: `Function` - A function containing all the routes, this function is created by using `composeRoutes`

### Returns

A Promise once fulfilled the promise returns the address string, otherwise it throws an error for you to catch

### Example

```js
const { router, response, methods, listen } = require('octoris')
const { send } = response
const { route, fixed, composeRoutes } = router
const { GET } = methods

function homeHandler () {
  return new Promise(resolve => resolve(send(200, 'Hello Home!')))
}

function aboutHandler () {
  return new Promise(resolve => resolve(send(200, 'Hello About!')))
}

const home = route([fixed('/')], [
  GET(homeHandler)
])

const about = route([fixed('about')], [
  GET(aboutHandler)
])

const routes = composeRoutes({ logger: true }, [about, home])

listen({ port: 3000 }, routes)
  .then(addr => console.log(`Server Listening on ${addr}`))
  .catch(console.error)
```

## middleware

**type**: `Object`

The middleware object is a series of built in middleware you can take advantage of through octoris. Check out the [middleware APIs here]().

Since each middleware can be different in how and where it is used, you should check each middlewares API from the link above.

## utils

**type**: `Object`

This utils object contains some helpful utilities that you can use within octoris. For more information check out the [utils API here](https://github.com/dhershman1/octoris/wiki/Utils)