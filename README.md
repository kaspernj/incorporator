# incorporator

Yet another merger for JS.

## Usage

### Merge two objects.

```js
import {incorporate} from "incorporator"

const data1 = {
  people: ["Kasper"],
  type: "nicePeople"
}

const data2 = {
  people: ["Christina"],
  mode: "lovelyPeople"
}

const merged = incorporate(data1, data2)

console.log(merged)
```

```js
{
  people: ["Kasper", "Christina"],
  type: "nicePeople",
  mode: "lovelyPeople"
}
```

### Replace array values

```js
import Incorporator from "incorporator"

const data1 = {
  people: ["Kasper"],
  type: "nicePeople"
}

const data2 = {
  people: ["Christina"],
  mode: "lovelyPeople"
}

const mergedObject = {}
const incorporator = new Incorporator({objects: [mergedObject, data1, data2]})

incorporator.replaceArrayIfExists(true)
incorporator.merge()

console.log(mergedOjbect)
```

```js
{
  people: ["Christina"],
  type: "nicePeople",
  mode: "lovelyPeople"
}
```

### Merge behavior and security

`incorporate` deep-merges plain objects and merges array values into the existing array (or replaces them with `replaceArrayIfExists(true)`), cloning nested values.

Keys named `__proto__`, `constructor` and `prototype` are skipped during the merge, so merging untrusted input (for example a parsed JSON request body) cannot pollute `Object.prototype`. This guard shipped in version 1.0.6; versions 1.0.5 and earlier are vulnerable to prototype pollution (CWE-1321) when they merge attacker-controlled objects.
