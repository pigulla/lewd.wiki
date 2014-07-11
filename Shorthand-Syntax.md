# Shorthand Syntax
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
`lewd([String, /x/])` | `lewd.array(String, /x/)` | Note the missing brackets
`lewd({ x: Number })` | `lewd.object({ x: Number })` | You can not use [options](./Conditions-Structure#allowing-extra-keys) with the shorthand notation
`lewd(/^[a-z]+/)` | `lewd.regex(/^[a-z]+/)` | 
`lewd(42)` | `lewd.literal(42)` | 
`lewd('foo')` | `lewd.literal('foo')` | 
`lewd(false)` | `lewd.literal(false)` | 
`lewd(Number, 'foo', /^x/)` | `lewd.some(Number, 'foo', /^x/)` | Takes any number of arguments
`lewd(function() {})` | `lewd.custom(function() {})` |

***

Most conditions wrap values automatically so you don't have to do that yourself. For instance, the most verbose way to define an object with two properties would be:
```javascript
lewd.object({
    x: lewd.Number(),
    y: lewd.array(lewd.Number(), lewd.range({ max: 10 }));
});
```
Leveraging lewd's auto-wrap feature, this can be written more concisely:
```javascript
lewd({
    x: Number,
    y: [Number, lewd.range({ max: 10 })]
});
```

In fact, conditions that take no parameters can even be used without actually invoking them:
```javascript
lewd({
    count: lewd.integer,
    date: lewd.isoDateTime,
    name: lewd.String
    ids: lewd.all([lewd.integer], lewd.unique))
});
```
Note, however, that if you do so you can't chain calls to `optional()` or `default()`. For consistency this also works for type conditions, although it really isn't needed since you can just pass in the the corresponding type constructor directly (see the table above).
