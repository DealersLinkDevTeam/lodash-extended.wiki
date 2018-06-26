# lodash-extended

A simple and useful utility extensions for Lodash.

<a name="installation"></a>
# [Installation](#installation)

```shell
  npm install @dealerslink/lodash-extended
```

<a name="usage"></a>
# [Usage](#usage)
lodash-extended replaces and extends lodash, so it only the lodash-extended module needs to be included in your code:

```js
  const _ = require('@dealerslink/lodash-extended');

  const data = { a: 'a', b: 'b' };
  // Use lodash as you normally would
  console.log(_.pick(data, ['a']);
```

<a name="api"></a>
# [API Reference](#api)

## _.isUnset(value) &#x27fe; boolean
Tests if the value provided is `null` or `undefined`

```js
  _.isUnset(null);
  _.isUnset(undefined);
  _.isUnset(false);
```

**Results**:
```
  true
  true
  false
```

## _.hasValue(value) &#x27fe; boolean
Tests if the value provided is not `null` or `undefined`

```js
  _.hasValue(null);
  _.hasValue(undefined);
  _.hasValue(false);
```

**Results**:
```
  false
  false
  true
```

## _.implies(a, b) &#x27fe; boolean
Test the logic imply operation a => b, providing the following truth table:

| A | B | Result |
| - | - | ------ |
| T | T | T |
| T | F | F |
| F | T | T |
| F | F | T |

## _.bool(value) &#x27fe; boolean
Coerces the `value` provided to a boolean value.

```js
  _.bool(false);
  _.bool(0);
  _.bool(0.0);
  _.bool('');
  _.bool(null);
  _.bool(undefined);
  _.bool(true);
  _.bool(1);
  _.bool(3.14);
  _.bool('abcd');
  _.bool([]);
  _.bool({});
  _.bool(() => {}));
```

**Results**:
```
  false
  false
  false
  false
  false
  false
  true
  true
  true
  true
  true
  true
  true
```