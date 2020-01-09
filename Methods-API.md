The methods API is pretty straight forward, it uses the same function for all methods, they're mostly re named for readability sake. 

```js
const { methods } = require('octoris')
```

## Available Methods

- `CONNECT`
- `DELETE`
- `GET`
- `HEAD`
- `OPTIONS`
- `PATCH`
- `POST`
- `PUT`
- `TRACE`

## Arguments
The arguments are the same for every method

- handler: `Function` - This is the function called on when the route is hit with that particular method
- middleware: `Function[]` - An array of functions that act as middle ware for that specific method (Optional)

### Usage

```js
const { methods } = require('octoris')

methods.GET(handler)
methods.POST(handler, [middleware])
```
