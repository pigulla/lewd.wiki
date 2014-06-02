# Custom Conditions
lewd can easily be extended with your own conditions by implementing a class that extends `lewd.Condition` (or `lewd.CoercableCondition`). Alternatively you can simply ask lewd to do the heavy lifting for you and just pass a plain old function to `lewd.custom` (or to `lewd` directly using the [autowrap](./Shorthand-Syntax) feature).
 
### Implementing a custom condition class
All you need to do in your subclass is to call the superclass constructor with the name of your condition and implement the generic `validate` method:
 
```javascript
// File MyCondition.js
var util = require('util'),
    lewd = require('lewd');

function MyCondition() {
    lewd.Condition.call(this, 'MyCondition');
}

util.inherits(MyCondition, lewd.Condition);

MyCondition.prototype.validate = function (value, path) {
    if (someFancyValidation(value)) {
        return value;
    }

    this.reject(value, path, 'That is unacceptable!');
};

module.exports = MyCondition;
```

Your application will then look something like this:
```javascript
var lewd =  require('lewd'),
    MyCondition = require('./MyCondition'),
    myCondition = new MyCondition();
    
var condition = lewd(myCondition);
```

### Custom conditions with coercion
If you wish to support coercion for your condition you need to extend `lewd.CoercableCondition` and implement the `_coerce` method. The superclass constructor expects two additional parameters, the condition that needs to be fulfilled if coercion is not enabled and the condition for the case that it is
  
Consider the following example which implements a condition that accepts booleans and coerces the strings `"true"` and `"false"` to their respective boolean values:
```javascript
var util = require('util'),
    lewd = require('lewd');

function MyCoercableCondition() {
    var strictCondition = lewd.Boolean(),
        coercableCondition = lewd.all(String, /^(true|false)$/);
        
    lewd.CoercableCondition.call(
        this, 'MyCoercableCondition',
        strictCondition, coercableCondition
    );
}

util.inherits(MyCoercableCondition, CoercableCondition);

MyCoercableCondition.prototype._coerce = function (value) {
    return value === 'true';
};
    
MyCoercableCondition.prototype.validate = function (value, path) {
    return CoercableCondition.prototype.validate.call(this, value, path, 'That is unacceptable');
};

module.exports = MyCoercableCondition;
``` 


### Simplified conditions
In most cases you will not need to go through the whole process of extending the base condition class. Instead you can just use a simple function:

```javascript
condition = lewd(function (value, path) {
    // do your validation here
});
condition(42);
```

Of course you can nest your custom validation like any other and also supply a custom error message:
```javascript
myCondition = lewd(myFunction);
condition = lewd({
    x: myCondition.because('i say so').optional(),
    y: Number
});
```

Custom conditions implemented in this way can not coerce values.

#### Failing a custom validation
There are four ways to signal lewd that your custom validation has failed:

 - call `this.reject(value, path, reason)`
 - throw a `lewd.ConditionViolationException`
 - return `false`
 - return a string with an error message

Any return value that is neither `false` nor a string is interpreted as the function having succeeded.

##### Calling `this.reject()`
The most straight forward mechanism of signaling lewd that the passed in value did not satisfy your condition is to call `this.reject` with the current value, its path and an error message: 

```javascript
lewd(function (value, path) {
    this.reject(value, path, 'This is unacceptable!');
});
```

Keep in mind that your error message can be overridden with a custom error message set via `because`.

##### Throwing a `lewd.ConditionViolationException`
This is the most "low level" way of failing a validation:

```javascript
lewd(function (value, path) {
    throw new lewd.ConditionViolationException(value, path, 'This is unacceptable!')
});
```

Note that throwing the exception manually will bypass the custom error mechanism, so using `this.reject` is the preferred way. lewd will ignore any other type of exception and let it bubble up to your application.

##### Returning `false`
If you return the boolean value `false` form your function, lewd will interpret it as a validation failure and generate a default error message.

##### Returning the error message directly
Any string returned from your function is interpreted as the validation having failed, and the string will be used as its error message.
