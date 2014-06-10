# Error Messages
When a condition fails it throws an exception with a detailed error message describing why and were the problem occurred. You can provide a custom error message by calling a condition's `because` method:
```javascript
var condition = lewd(String).because('must be a string');
condition(42);  // throws an exception with the above message
```

Custom error messages are usually not necessary for simple conditions. However, composite conditions like `all` and `some` have very generic descriptions like "not all conditions are satisfied" so providing your own can be helpful.
```javascript
lewd.all(
    Number,
    lewd.some(
        lewd.range({ min: 0, max: 5 }),
        lewd.range({ min: 10, max: 20 }
    )
).because('must be a number between 0 and 5 or 10 and 20');
```

To reset a condition to using its default messages, simply invoke `because` without arguments:
```javascript
// Reset to the default message
condition.because();
```

### Templating
The message text can contain placeholders to insert parts of the original error. Besides condition-specific variables you can also use the following:

 - `originalMessage: string`  
   the original description
 - `path: Array.<string>`  
   the path to the location in the object where the validation failed
 - `pathStr: string`  
   the stringified version of `path`
 - `value: *`  
   the value that failed validation
 - `valueStr: string`  
   a human-readable version of `value`

You can find more information about these properties in the section about [validation failures](./Getting-Started#the-path-and-pathstr-properties).

So in practice your custom error message may look like this:
```javascript
lewd(String).because('The error "${originalMessage}" occurred at location ${pathStr}');
```
