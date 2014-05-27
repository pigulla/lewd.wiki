# Custom Conditions
lewd can easily be extended with your own conditions. All you have to do is define a function that takes two arguments, the value to validate and the path to that value, and throws a `ConditionViolationException` if the value is not acceptable:
```javascript
function myValidator(value, path) {
    if (...) {
        throw new lewd.ConditionViolationException(
            value, path, 'The value is not acceptable!'
        );
    }
    // no need to do anything if the value is good
}
```
To actually use your custom function simply pass it to `lewd` which will take care of the rest:
```javascript
condition = lewd(myValidator);
condition(42);

// or in a more complex scenario:
condition = lewd({
    x: lewd.all(Number, lewd(myValidator))
});
```

Of course you can also have custom error messages:
```javascript
myCondition = lewd(myValidator);
condition = lewd({
    x: condition.because('i say so'),
    y: Number
});
```
