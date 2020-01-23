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

This logger is strictly for octoris state, and error handling. When it comes to your routing and other tools, you can either use the logger attached to the context object, or use your own in it's place whether it's middleware or just a logger function.