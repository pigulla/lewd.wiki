## Custom Error Messages
When a condition fails it throws an exception with a detailed error message describing why and were the validation failed. You can provide a custom error message by calling a condition's `because` method:
```javascript
var condition = lewd(String).because('must be a string');
condition(42);  // throws an exception with the above message
```

Custom error messages are usually not necessary for simple conditions. However, composite conditions like `all` and `some` have very generic descriptions like "not all conditions are satisfied" so providing your own can be very helpful.
```javascript
lewd.all(
    Number,
    lewd.range({ min: 0, max: 5 }),
    lewd.range({ min: 10, max: 20 }
).because('must be a number between 0 and 5 or 10 and 20');
```

##### Templates
The message text can contain placeholders to insert parts of the original error. Specifically, you can use `originalMessage` (the generic text) and `path` (a string describing the location of the error):
```javascript
lewd(String).because('The error "${ originalMessage }" occurred at location ${ path }');
```

## Shorthand Syntax
Most conditions can also be created via a shortened syntax using the overloaded `lewd` function itself:

Shorthand Syntax | Regular Syntax| Notes
--- | --- | ---
`lewd(Array)` | `lewd.Array()` | 
`lewd(Boolean)` | `lewd.Boolean()` | 
`lewd(null)` | `lewd.null()` | 
`lewd(Number)` | `lewd.Number()` | 
`lewd(Object)` | `lewd.Object()` | 
`lewd(String)` | `lewd.String()` | 
`lewd(undefined)` | `lewd.undefined()` | 
`lewd([1, 2, 3])` | `lewd.array(1, 2, 3)` | Note the missing brackets
`lewd({ x: Number })` | `lewd.object({ x: Number })` | 
`lewd(/^[a-z]+/)` | `lewd.regex(/^[a-z]+/)` | 
`lewd(42)` | `lewd.literal(42)` | 
`lewd('foo')` | `lewd.literal('foo')` | 
`lewd(false)` | `lewd.literal(false)` | 
`lewd(Number, 'foo', /^x/)` | `lewd.some(Number, 'foo', /^x/)` | Takes any number of arguments
`lewd(Set(['a', 'b']))` | `lewd.some('a', 'b')` | uses [harmony-collections](https://github.com/Benvie/harmony-collections)
