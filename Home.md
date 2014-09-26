# lewd
> lewd is an intuitive and easy to use data validation library inspired by Python's [voluptuous](https://github.com/alecthomas/voluptuous).

### What does it do?
It validates plain data, which typically comes from a call to `JSON.parse`. You can use it for other sources but you need to be careful (see the following section).

The purpose of this library is to do syntactic validation, i.e. to determine whether some value *looks* right. If the validator finds something that smells funny, it will throw an exception and tell you what the problem was and where it occurred.

You can think of lewd as a less powerful but much more concise and simpler to use version of [json-schema](http://json-schema.org/).

### What does it *not* do?
lewd is not meant to validate your data semantically, so there is no explicit support for non-local validations that require cross-referencing other parts of the input data. For simple situations like "the value of property x must be larger than the value of property y" this is [not a problem](./Advanced-Usage#validating-related-values). However, more complex validations such as "if property x is a string, then property y must be a number" should probably be handled by your application.

Also, only native JSON types are validated, namely strings, numbers, booleans, null, and arrays and objects are validated. If you feed lewd anything else (for example date objects, regular expressions, or objects with a non-empty prototype) it may behave unexpectedly or even break (although lewd tries its best to provide error messages that are actually helpful).


### What does it look like?
Let's assume you want to make sure an object contains the properties `x` (which must be a number) and `y` (which must be an array of strings). With lewd you can simply write:
```javascript
var data = { x: 42, y: ['a', 42, 'b'] };
var condition = lewd({
    x: Number,
    y: [String]
});

// will throw an exception because 42 is not a string
condition(data);
```

You can also construct more complex validation structures. For instance, if you want to ensure a list only contains strings that start with "1" and  booleans (in any combination), you can do this:

```javascript
condition = lewd.array(lewd.some(lewd.all(String, /^1/), Boolean)),
```

## Installation
lewd has been tested on Node.JS 0.10 and later, it may or may not work on earlier versions. It can be installed via `npm` like any other module:

    npm install --save lewd
    
You can then simply require the module:

```javascript
var lewd = require('lewd');

var condition = lewd(Boolean);
condition(42); // fails because 42 is not a boolean value
```

As of 0.6.0 lewd can be used in the browser as a [UMD](https://github.com/umdjs/umd) module which can be found in the `dist` folder. Please note that this feature is still experimental. 

## Getting Started
Validation is done in two steps. First, a condition is generated. Values can then be validated against that condition.

```javascript
var condition = lewd.Boolean();
condition(true);  // validates successfully
```

In the examples you will frequently see these two steps combined:
```javascript
lewd.Boolean()('not a boolean');  // validation will fail
```
For a more complete overview please take a look at the [getting started](./Getting-Started) and the [example](./Examples) pages as well as the [list of built-in conditions](./Conditions).


## Contributing
You found a bug, fixed a typo or came up with a cool new feature? Feel free to open issues or send pull requests and I'll do my best to merge them. Please make sure you add tests as needed and reference the issue number in your commit (please open one if necessary). Pull requests must not break any JSHint and JSCS rules or let the test coverage drop below 100% (`npm test` is your friend).
