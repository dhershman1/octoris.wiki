The router API is the foundation level tools needed to build and handle routing throughout your application.

```js
const { router } = require('octoris')
```

## fixed(uri)

A function that setups a static route value should be used with the [route](#routeroutepath-methods-middleware) function

### Arguments

- uri: `String` - A piece of the route you are building

### Usage

```js
fixed('home')

fixed('/')
```

## param(p)

Sets up a piece of the route to expect parameters to be recorded

### Arguments

- p: `String` - The path to listen to this will also be the name within the params object when the route is hit

### Usage

```js
param('id')

param('foobar')
```

## all()

The all function acts the same as `fixed` and `param` but it's mission is to be a catch all route. It takes no arguments and is passed to the `route` function the same as the other two.

### Usage

```js
all()
```

## route(routePath, methods, middleware)

The basic function used to create a route

### Arguments

- routePath: `Array` - An array that builds out a path to listen on
- methods: `Array` - An array of different http methods to listen for
- middleware: `Array` - An array of middleware functions to apply to this route (Optional)

### Usage

```js
route([fixed('home')], [GET(handler)])
route([fixed('about')], [GET(handler)], [someMiddleware])
```

### Returns

A new Map of the built out route

## concatRoutes(root, routes)

Takes an array of route maps and attaches them to a root map as branches

### Arguments

- root: `Map` - The root level we want to attach to
- routes: `Map[]` - An array of maps we want to attach to our root Map

### Usage

```js
const home = route([fixed('home')], [
  GET(homeHandler),
  POST(homeHandler)
])

const account = route([fixed('account')], [
  GET(accHandler)
])

const dash = route([fixed('dashboard')], [
  GET(dashHandler)
])

const main = concatRoutes(home, [account, dash])
```

The above `main` constant now represents `/home`, `/home/account`, and `/home/dashboard`

## composeRoutes(opts, routes, middleware)

One of the single most important functions, this will take **all** of your routes and combine them into a single function which can be provided to `listen` for your application.

### Arguments

- opts: `Object` - The options to compose with routes (affects context)
- routes: `Map[]` - All the different branches built out by your routes
- middleware: `Function[]` - An array of functions that will act as middleware for the entire route regardless of http method (optional)

### Options

```js
{
  logger: false
}
```

### Usage

```js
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
```
