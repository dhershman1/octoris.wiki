The reponse API is used to create responses back to the requester from the application

```js
const { response } = require('octoris')
```

## send(code, data)

**Curried**: Yes

This is the most basic of responses, useful for pretty much most requests.

### Arguments

- code: `Number|String` - This is the status code to set for your response
- data: `Any` - This is the data value you are sending back to the requester

### Usage

```js
// Most basic usage
send(200, 'Some text Data!')

const OK = send(200)
const NOTFOUND = send(404)
const ERR = send(500)

OK('Some text data!')
NOTFOUND('Couldn\'t find that one Jim!')
ERR('Oh crap somethings borked')
```

## json(code, data)

The json response function allows you to send JSON data back to your requester

### Arguments

- code: `Number|String` - This is the status code to set for your response
- data: `Any` - This is the data value you are sending back to the requester

### Usage

```js
// Basic usage
json(200, { data: 'ok' })

const OK = json(200)

OK({ data: 'ok' })
```

## redirect(url, data)

Handles redirect requests for you

### Arguments

- url: `String` - The url we want to redirect too
- data: `Any` - Information/data to provide to the requester

### Usage

```js
// Basic usage
redirect('google.com', 'Testing 123')

const goToGoogle = redirect('google.com')

goToGoogle('Testing 123')
```

