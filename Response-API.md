The reponse API is used to create responses back to the requester from the application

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
