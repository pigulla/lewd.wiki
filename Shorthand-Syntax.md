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
`lewd(Set(['a', 'b']))` | `lewd.some('a', 'b')` | Uses [harmony-collections](https://github.com/Benvie/harmony-collections)
