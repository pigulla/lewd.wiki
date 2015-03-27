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
The simplest way to validate arrays is to invoke lewd with an array containing one or more conditions that need to be satisfied. For instance, if you want to make sure an array contains only numbers you can do:
```javascript
validator = lewd([Number]);
```

To limit these numbers to the interval [1;7] just add a `range` condition to the list:
```javascript
validator = lewd([
    Number,
    lewd.range({ min: 1, max: 7 }
]);
```
**Side Note**: This differs from voluptuous in that the expressions inside the array are `and`ed instead of `or`ed.

### Validating Objects
In most cases you will want to define objects with properties, some of which will be optional. You can express these structures like this:
```javascript
validator = lewd({
    name: String,
    age: lewd.optional(Number),
    sex: lewd.some('male', 'female').optional()
});
```
The notations `lewd.optional(condition)` and `condition.optional()` are equivalent and you can chose whichever you like. In order to keep things easy to read it's probably better not to mix the two. 

***

### "Asynchronous" validations

lewd does not currently support asynchronous validation. However, for Node.js-developers a pseudo-async interface is available:
 
```js
validator = lewd(...);
validator.verify(value, function (error, result) {
    // ...
});
```

This function is only asynchronous in the sense that it is executed on `[process.nextTick](https://nodejs.org/api/process.html#process_process_nexttick_callback)`. 

***

### Handling validation failures
When a validator fails it throws an `ConditionValidationException` which you should catch and handle. They have a `message` property describing the nature of the error that occurred:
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
Also, you can utilize the following properties to construct more helpful messages for the user of your application:

##### The `path` and `pathStr` properties
The `path` property contains the "path" from the root of the validated value to the item that actually caused the validation to fail. Each object and array adds a step by appending the name of the key or the index of the element to the path array, respectively. For top level values, i.e. values that are not contained in an array or object, the `path` array is empty. 

For instance, if an array has an invalid value at index two, the corresponding path will be `[2]`. If an object has an invalid property `x`, the path will be `['x']`. For more deeply nested objects and arrays the path property will obviously contain more entries:
```javascript
var o = { x: [{ a: 42 }] }
// the path of the value 42 is ['x', 0, 'a']
```

For convenience, a stringifed version of `path` is readily available as `pathStr`. It uses the same format as [JSON Pointer](http://tools.ietf.org/html/rfc6901) except that it prepends `$k:` if it needs to reference a key instead of a value. So given some object `{ a: 42 }`, the value of property `a` would be referenced as `/a` whereas the key itself is `/$k:a`.

##### The `value` and `valueStr` properties
The raw value that caused the validation to fail is stored in the exception's `value` property. If you want to display that value when creating your actual error message you may want to use the `valueStr` property instead, which contains an already stringified, human-readable version of `value`. It will, for instance, show `<string:30>"some re..."` instead of `"some really really long string"`.
