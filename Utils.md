Octoris comes with some useful utilities built right into the framework

```js
const { utils } = require('octoris')
```

## mergeMaps(listOfMaps)

Takes a list(array) of maps and merges them into a singular branching model

### Arguments

- listOfMaps: `Map[]` - The array of maps we wish to merge

### Usage

```js
const foo = new Map([['a', 'hello']])
const bar = new Map([['b', 'goodbye']])

mergeMaps([foo, bar])
// => Map { 'a' => 'hello' 'b' => 'goodbye' }
```

## findInMap(pred, map)

A find function that iterates through a map and runs a provided pred function on each value. Returning the found value or `undefined`

### Arguments

- pred: `Function` - The pred function used for each value in the map
- map: `Map` - The map we are to search through

### Usage

```js
findInMap(x => x > 2, Map { 'a' => 1 'b' => 2 'c' => 3 }) // => 3
```

## set(key, data, map)

Takes a provided map and provided data value and sets it within the map

### Arguments

- key: `String` - The key to the set data to within the map
- data: `Any` - The data value to set with our key
- map: `Map` - The map we are adding the data too

### Usage

```js
set('b', 2, Map { 'a' => 1 }) // => Map { 'a' => 1 'b' => 2 }
```

## get(key, map)

Grabs a value from a provided map using a given key

### Arguments

- key: `String` - The key to pull from the map
- map: `Map` - The map to get data from

### Usage

```js
get('b', Map { 'a' => 1 'b' => 2 }) // => 2
```
