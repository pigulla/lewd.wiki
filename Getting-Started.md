# Getting Started

### Validating atomic values
The most basic validation lewd can do are atomic values, i.e. strings, numbers, booleans and null:
```javascript
var validator = lewd.Number();
validator(42);    // passes
validator('42');  // throws an exception
```

This can also be written more concisely like so:
```javascript
var validator = lewd(Number);
validator(42);
```

Take a look at the [shorthand syntax](./Shorthand-Syntax) page to see all the ways how the lewd function can be utilized.

### Validating Arrays
The simplest way to validate arrays is to invoke `lewd` with an array containing a list of acceptable conditions. For instance, if you want to make sure an array contains only numbers or strings you can do:
```javascript
validator = lewd([Number, String]);
```

You can of course also use more interesting conditions:
```javascript
// make sure an array only contains numbers between one and nine
validator = lewd([Number, lewd.range({ min: 1, max: 9 }]);
```

### Validating Objects
In most cases you will want to define objects with properties, some of which will oftentimes be optional You can express these structures in lewd like this:
```javascript
var lewd = require('lewd');
var validator = lewd({
    name: String,
    age: Number,
    sex: lewd('male', 'female')
}, { optional: ['sex', 'age'] });
```
These definitions can be nested as deeply as you want.

### Handling validation failures
When a validator fails it throws an `ConditionValidationException` which you should catch and handle. These exceptions have a `message` property which you can use to display error messages. To do so you can also access the `path` property that contains information as to where the validation failed:
```javascript
try {
    lewd([String])(['a', 'b', 42, 'd']);
} catch (e) {
    if (e instanceof lewd.ConditionValidationException) {
        console.warn('Condition failed at: ' + e.path.join('.') + ': ' + e.message);
    } else {
        // this shouldn't happen but just in case
    }
}
```

##### The `path` property
The `path` property contains the "path" from the root of the validated value to the item that actually caused the validation to fail. For instance, if an array has an invalid value at index two, the corresponding path will be `['#2']`. If an object has an invalid property `x`, the path will be `['x']`. For more deeply nested objects and arrays the path property will obviously contain more entries:
```javascript
var o = { x: [{ a: 42 }] }
// the path of 'a' is ['x', '#0', 'a']
```