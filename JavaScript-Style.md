We try and enforce most of our style rules with eslint.
Here's a list of style rules which are not currently enforced automatically.

## Use _ prefix for private members of classes.

```js
class List<T> {
  _values: Array<T>;
  constructor() {
    this._values = [];
  }
}
```

## Don't implicitly convert values to Boolean. 

This:
```js
if (x == null) { ... }
```
Not:
```js
if (!x) { ... }
```

TODO: Add more rules here ...