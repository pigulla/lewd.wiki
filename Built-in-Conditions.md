# Built-in Conditions
lewd comes with a variety of built-in conditions:

##### Type
- [Array](#lewdarray)
- [Boolean](#lewdboolean)
- [null](#lewdnull)
- [Number](#lewdnumber)
- [Object](#lewdobject)
- [String](#lewdstring)
- [undefined](#lewdundefined)

##### Logic
 - [all](#lewdall)
 - [none](#lewdnone)
 - [not](#lewdnot)
 - [some](#lewdsome)

##### Structure
- [array](#lewdarray-1)
- [object](#lewdobject-1)

##### Content
- [len](#lewdlen)
- [literal](#lewdliteral)
- [range](#lewdrange)
- [regex](#lewdregex)

##### Specialized
- [integer](#lewdinteger)
- [isoDateTime](#lewdisodatetime)

***

## Type Conditions
The expected type of all type conditions are available within the message template via `${type}`, e.g. `lewd(Number).because('expected was: ${type}')`.

### lewd.Array
Ensure that a value is an array.

```javascript
lewd.Array()([1, 2, 3]);  // validates successfully
lewd.Array()(42);         // fails
```    
Do not confuse this condition with `lewd.array` in lower case. This condition does nothing but a simple type check whereas `lewd.array` also validates the content, i.e. the individual array elements.

### lewd.Boolean
Ensure that a value is of type `boolean`.

```javascript
lewd.Boolean()(true);  // validates successfully
lewd.Boolean()(42);    // fails
```

### lewd.null
Ensure that a value is `null`.

```javascript
lewd.null()(null);  // validates successfully
lewd.null()('');    // fails
```

### lewd.Number
Ensure that a value is of type `number`.

```javascript
lewd.Number()(42.13);  // validates successfully
lewd.Number()('42');   // fails
```

### lewd.Object
Ensure that a value is of type `object`. 

```javascript
lewd.Object()({});          // validates successfully
lewd.Object()(null);        // fails
lewd.Object()(new Date());  // fails (not a plain object)
```
    
Keep in mind that this condition only accepts plain JavaScript objects, i.e. objects created via the `Object` constructor (as is the case with objects created from deserialized JSON data).

Do not confuse this condition with `lewd.object` in lower case. This condition does nothing but a simple type check whereas `lewd.object` also validates the content, i.e. the properties and their values.


### lewd.String
Ensure that a value is of type `string`.

```javascript
lewd.String()('hello');  // validates successfully
lewd.String()(42);       // fails
```
    
### lewd.undefined
An "accept anything" condition that never refutes a value.

```javascript
lewd.undefined()('hey');  // validates successfully
lewd.undefined()(null);   // validates successfully
```

This condition is useful if you want to want to make sure an object has a specific key but don't care about its value:

```javascript
lewd({ myKey: undefined });
```

***

## Logical Conditions
If no conditions are specified, `all`. `some` and `none` will accept any value.

### lewd.all
Validates that a value is not refused by at least one of the given conditions.
```javascript
// checks if a value starts and ends with an 'x'
condition = lewd.all(/^x/, /x$/);
condition('xox');  // validates successfully
condition('x!');   // fails
```

### lewd.none
Validates that a value is refused by all of the given conditions.
```javascript
// checks if a value is neither a number nor a boolean
condition = lewd.none(Number, Boolean);
condition('42');  // validates successfully
condition(42);    // fails
```

### lewd.not
Validates that a value does not pass the given condition.
```javascript
// check if a value is not a number
condition = lewd.not(Number);
condition('x');  // validates successfully
condition(42);   // fails
```

### lewd.some
Validates that a value is not refused by all of the given conditions.
```javascript
// checks if a value is either a number, string or null
condition = lewd.some(Number, String, null);
condition('x');    // validates successfully
condition(false);  // fails
```

***

## Structural Conditions

### lewd.array
Ensures that the value is an array and all its elements satisfy the given condition.

```javascript
condition = lewd.array(Number);
condition([]);        // validates successfully
condition([13, 42]);  // validates successfully
condition(42);        // fails (42 is not an array)
condition(['42']);    // fails ('42' is not a number)
```

If more than one parameter is given the values must satisfy *all* of them:
```javascript
lewd.array(String, /^1/, /1$/);  // only match strings that start and end with '1'
lewd.array(String, Number);      // always fails, a value can only be of one type
``` 
If no parameter is given the behaviour is identical to that of `lewd.Array()`, i.e. it only requires the value to be an array and no restrictions are imposed on its values.

### lewd.object
Ensures that the value is an object with the specified keys and values. This is probably the most frequently used condition so it is explained in more detail.

In its simplest form the object condition takes a single object as its argument. When asked to validate a value it will match that value's properties. Validation will fail if any properties are missing or unexpected:

```javascript
condition = lewd.object({ x: Number, y: /^x/, z: undefined });
condition({ x: 42, y: 'xyz', z: null });    // validates successfully
condition({ x: 42, y: 'xyz' });             // fails (key 'z' missing)
condition({ x: 42, y: 'x', z: 42, q: 0 });  // fails (key 'q' is unexpected)
```

##### Allowing extra keys
If you want to allow keys that are not explicitly specified you can set the `allowExtra` config option:
```javascript
condition = lewd.object({ x: String }, { allowExtra: true });
condition({ x: '', y: null });  // validates
```

##### Optional and required keys
By default all specified keys are required. If you want to make certain keys optional you can mark them as such using `lewd.optional`:
```javascript
condition = lewd.object({
    x: Number,
    y: lewd.optional(Boolean)
});
condition({ x: 42 });            // validates
condition({ x: 42, y: true });   // validates
condition({ x: 42, z: false });  // fails (key 'z' is unexpected)
```

In cases where the object you are describing has more optional than required keys it makes sense to mark those instead. To do so you can change the default from *required* to *optional* by setting the `byDefault` option and using `lewd.required()`:
```javascript
// the following statements are equivalent:
lewd.object({ x: Number, y: lewd.optional(Boolean) });
lewd.object({ x: Number, y: lewd.optional(Boolean) }, { byDefault: 'required' });
lewd.object({ x: lewd.required(Number), y: Boolean }, { byDefault: 'optional' });
```

##### Validating keys and values generically
Sometimes you can't (or don't want to) explicitly list all valid keys or values. In these cases you can use the `keys` and `values` config options, respectively. They accept any condition and are applied to all keys or values that are not otherwise specified:
```javascript
condition = lewd.object({ x: String }, { keys: /^[a-z]+$/, values: Number });
condition({ x: '', y: 42, z: 0 });  // validates
condition({ x: '', y: '42' });      // fails (the value '42' is not a number)
condition({ x: '', Y: 42 });        // fails (42 does not match the regular expression)
```
If you specify the `keys` or `values` option, `allowExtra` automatically defaults to `true`.

You can also use a shortcut notation and specify the keys and values conditions inside the object itself using the special keys `$k` and `$v`:
```javascript
condition = lewd.object({ $k: /^[a-z]+$/, $v: Number, x: String });
```
Obviously, doing so means you can't put any conditions on the actual keys `$k` and `$v`. If you specify both `$k` and the `keys` option (or `$v` and the `values` option) the option takes precedence and `$k` and/or `$v` are treated as regular keys.

##### Removing extra keys
There are cases where you want to make sure the object you're working with does not have any unexpected keys, but you don't want the validation to fail because of them. This can be achieved by setting the `removeExtra` option. If set to true, all properties are silently removed where the key is either unexpected or did not validate successfully.
```javascript
data = { a: 1, b: '2', c: 3 };
condition = lewd.object(
    { a: Number, b: String },
    { removeExtra: true }
);

// validation succeeds, data is now: { a: 1, b: '2' }
```
When `removeExtra` is enabled the object will effectively never fail validation due to invalid or extraneous keys (because any failed validation will simply cause the corresponding property to be removed). 

##### Template data
When a missing or unexpected key is found the message template can access its name via `${key}`.

***

## Content Conditions
These conditions take a closer look at the values themselves. They usually require the value to be of a certain type and may implicitly cast the value to that type if needed (which you may or may not want).

### lewd.len
Ensures that a value's length is within a certain numeric range. This condition will fail if the passed-in value is neither a string nor an array.

```javascript
condition = lewd.len({ max: 3 });
condition([1, 2, 3]);  // validates successfully
condition('Hi');       // validates successfully
condition({ x: 42 });  // fails
```

There are four options available:

  - `min` (number): the minimum allowed value (defaults to `0`)
  - `max` (number): the maximum allowed value (defaults to `Infinity`)
  - `minInclusive` (boolean): if `false`, do not allow the `min` value itself (defaults to `true`)
  - `maxInclusive` (boolean): if `false`, do not allow the `max` value itself (defaults to `true`)

##### Template data
The config options are also available within the message template, e.g. via `${max}`.

### lewd.literal
Ensures that a value matches the specified value *exactly*. The comparison is made using the `===` operator so be careful when using this with numbers.
```javascript
condition = lewd.literal('42');
condition('42');   // validates successfully
condition(42);     // fails (it's a number, not a string)
condition(' 42');  // fails (has a preceding whitespace)
```
This condition only accepts primitive values, i.e. strings, numbers, booleans and null.

##### Template data
When a value does not match the message template can access the expected value via `${literal}` (and in human-readable form via `${literalStr}`).

### lewd.range
Ensures that a value is within a certain numeric range.
```javascript
condition = lewd.range({ min: 2 });
condition(42);  // validates successfully
condition(0);   // fails
condition('4'); // validates successfully because '"4" > 2' evaluates to true
```

There are four options available:

  - `min` (number): the minimum allowed value (defaults to `-Infinity`)
  - `max` (number): the maximum allowed value (defaults to `Infinity`)
  - `minInclusive` (boolean): if `false`, do not allow the `min` value itself (defaults to `true`)
  - `maxInclusive` (boolean): if `false`, do not allow the `max` value itself (defaults to `true`)

Remember that this condition will be evaluated using the `>` and `<` operators. Thus, it only makes sense to be used on numbers.

##### Template data
The config options are also available within the message template, e.g. via `${max}`.

### lewd.regex
Ensures that a value matches a given regular expression.
 
```javascript
condition = lewd.regex(/^[A-Z]/);
condition('Hello!');  // validates successfully
condition('hello!');  // fails
```
     
Remember that any value validated by this condition will automatically be cast to a string. Thus, it only really makes sense to be used on strings or numbers.

***

## Specialized Conditions

### lewd.integer
Ensures that a value is an integer. Since there is no actual integer data type in JavaScript this condition instead checks if the value is a number and (when cast to a string) matches the regular expression `^-?\d+$`.
```javascript
condition = lewd.integer();
condition(13);     // validates successfully
condition(-17.0);  // validates successfully
condition(42.01);  // fails
```

### lewd.isoDateTime
Ensures that a value is a string in [ISO 8601 extended format](http://en.wikipedia.org/wiki/ISO_8601) that is parsable by the `Date.parse` method.
```javascript
condition = lewd.isoDateTime();
condition('2014-01-22T00:00:00.000Z');  // validates successfully
condition('2014-01-22T25:00:00.000Z');  // fails (invalid hour part)
```
