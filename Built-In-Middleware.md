Octoris ships with built in middleware, currently there is only one middleware built into octoris directly.

Available Middleware:

- `serveStatic`

## serveStatic(loc)

Statically serves items when the provided location route is hit (think like `express.static()`) This is meant to be mainly used as a Global Stage middleware.

### Arguments

- loc: `String` - The directory to listen to and use

### Usage

```js
const { middleware, router } = require('octoris')

router.composeRoutes({}, [route], [middleware.serveStatic('public')])
```

Now anything that hits the `public` folder path will immediately use the static middleware instead of a route method. The middleware also ends and automatically sends the response back.
