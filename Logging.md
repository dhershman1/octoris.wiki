Octoris has built in functionality that allows you to take advantage of logging within the framework.

You can write these logs to a file somewhere for later use, etc.

The way this works is passing the `logger` option to the `composeRoutes` function

## Usage

You can pass the `logger` option different data for different results. For instance if you provide it with just the boolean `true` then it defaults to using the standard `pino` logger.

```js
composeRoutes({ logger: true })
```

You can also pass this an object of options that conform to the `pino` options set. [Which you can see here](https://github.com/pinojs/pino/blob/HEAD/docs/api.md#options)

```js
composeRoutes({ logger: {
    level: 'info',
    file: '/path/to/file' // Will use pino.destination()
  }
})
```

## Logging From Context

The logger is available to you if you wish to use it from within the context

```js
function routeHandler (ctx) {
  ctx.logger.info('Handling route!')

  return send(200, 'route handled')
}
```

Keep in mind that if you do have a file being saved for logging, these logs will also be saved to that file

> **Warning**: Trying to use the logger without passing an option to enable it will result in an error for the function not being defined.
