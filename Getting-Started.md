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
The simplest way to validate arrays is to invoke `lewd` with an array containing a list of acceptable conditions. For instance, if you want to make sure an array contains only numbers you can do:
```javascript
validator = lewd([Number]);
```

You can of course also use more interesting conditions:
```javascript
// make sure an array only contains numbers between 1 and 5 or 8 and 12
validator = lewd([
    Number,
    lewd.range({ min: 1, max: 5 },
    lewd.range({ min: 8, max: 12 }
]);
```
The elements of the definition array are interpreted as conditions, which must all be satisfied.

### Validating Objects
In most cases you will want to define objects with properties, some of which will oftentimes be optional You can express these structures in lewd like this:
```javascript
var lewd = require('lewd');
var validator = lewd({
    name: String,
    age: lewd.optional(Number),
    sex: lewd.optional('male', 'female')
});
```
These definitions can be nested as deeply as you want.

***

### Handling validation failures
When a validator fails it throws an `ConditionValidationException` which you should catch and handle. These exceptions have a `message` property describing the nature of the error that occurred:
```javascript
try {
    lewd([String])(['a', 'b', 42, 'd']);
} catch (e) {
    if (e instanceof lewd.ConditionValidationException) {
        console.warn('Data is invalid because: ' + e.message);
    } else {
        // conditions really shouldn't throw any other exceptions,
        // but just in case
        throw e;
    }
}
```

These exceptions also have the following properties you can utilize to construct more helpful messages to the user of your application:

##### The `path` and `pathStr` properties
The `path` property contains the "path" from the root of the validated value to the item that actually caused the validation to fail. Each object and array adds a step by appending the name of the key or the index of the element to the path array, respectively. For top level values, i.e. values that are not contained in an array or object, the `path` array is empty. 

For instance, if an array has an invalid value at index two, the corresponding path will be `['#2']`. If an object has an invalid property `x`, the path will be `['x']`. For more deeply nested objects and arrays the path property will obviously contain more entries:
```javascript
var o = { x: [{ a: 42 }] }
// the path of the value 42 is ['x', '#0', 'a']
```

For convenience, a stringifed version of `path` is readily available as `pathStr`. It is the same as `e.path.join('.')`  except that it defaults to `.` (instead of the empty string) for top level values.

##### The `value` and `valueStr` properties
The raw value that caused the validation to fail is stored in the exception's `value` property. If you want to display that value when creating your actual error message you may want to use the `valueStr` property which contains an already stringified, human-readable version of `value`. It will, for instance, show `<string:30>"some re..."` instead of `"some really really long string"`.
