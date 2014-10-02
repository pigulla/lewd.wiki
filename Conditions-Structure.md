# Structural Conditions

## lewd.array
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

## lewd.object
Ensures that the value is an object with the specified keys and values. This is probably the most frequently used condition so it is explained in more detail.

In its simplest form the condition takes a single object as its argument. When asked to validate a value it will compare its properties and fail if any of them are missing or unexpected:

```javascript
condition = lewd.object({ x: Number, y: /^x/, z: undefined });
condition({ x: 42, y: 'xyz', z: null });    // validates successfully
condition({ x: 42, y: 'xyz' });             // fails (key 'z' missing)
condition({ x: 42, y: 'x', z: 42, q: 0 });  // fails (key 'q' is unexpected)
```

#### Allowing extra keys
If you want to allow keys that are not explicitly specified you can set the `allowExtra` config option:
```javascript
condition = lewd.object({ x: String }, { allowExtra: true });
condition({ x: '', y: null });  // validates
```

#### Optional and required keys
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
You can also explicitly forbid keys with the `forbidden` function, so you could write `lewd.Number().forbidden()`. In most cases you will have no need to do this, but there are [situations ](./Advanced-Usage#example) where it can be useful. 

In cases where the object you are describing has more optional than required keys it makes sense to mark those instead. To do so you can change the default from *required* to *optional* by setting the `byDefault` option and using `lewd.required()`:
```javascript
// the following statements are equivalent:
lewd.object({ x: Number, y: lewd.optional(Boolean) });
lewd.object({ x: Number, y: lewd.optional(Boolean) }, { byDefault: 'required' });
lewd.object({ x: lewd.required(Number), y: Boolean }, { byDefault: 'optional' });
```

You can also use the following alternative syntax:
```javascript
lewd(Number).optional();  // the same as lewd.optional(Number)
```

It is also possible to mark all properties of an object as optional or required (overriding whatever their current status is):
```javascript
// Remember, by default all keys are required
var condition = lewd({ s: String, n: Number, o: Object });

// Now we make them optional
cond.allOptional();
```
This can be useful if you want to support [PATCH](http://tools.ietf.org/html/rfc5789) requests and need to relax your specification.

#### Validating keys and values generically
Sometimes you can't (or don't want to) explicitly list all valid keys or values. In these cases you can use the `keys` and `values` config options, respectively. They accept any condition and are applied to all keys or values that are not otherwise specified:
```javascript
condition = lewd.object({ x: String }, { keys: /^[a-z]+$/, values: Number });
condition({ x: '', y: 42, z: 0 });  // validates
condition({ x: '', y: '42' });      // fails (the value '42' is not a number)
condition({ x: '', Y: 42 });        // fails ('Y' does not match the regular expression)
```
If you specify the `keys` or `values` option, `allowExtra` automatically defaults to `true`.

You can also use a shortcut notation and specify the keys and values conditions inside the object itself using the special properties `$k` and `$v`:
```javascript
condition = lewd.object({ $k: /^[a-z]+$/, $v: Number, x: String });
```
Obviously, doing so means you can't put any conditions on the actual keys `$k` and `$v`. If you specify both `$k` and the `keys` option (or `$v` and the `values` option) the option takes precedence and `$k` and/or `$v` are treated as regular keys.

#### Removing extra keys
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

#### Ignoring extra functions
lewd is meant to work on "JSON objects" which can by definition not contain any functions. A different but related use case is validating command line options, e.g. with [argparse](https://www.npmjs.org/package/argparse). argparse returns an object that contains functions in addition to the actual parameters from the command line. You can force lewd to ignore these by setting the `ignoreExtraFunctions` flag:
```javascript
// configure argparse
var options = parser.parseArgs(),
    condition = lewd.object({ /* ... */ }, { ignoreExtraFunctions: true });

condition(options); // ignores additional functions like "isset" 
```

#### Default values
For optional properties a default value can be provided via `.default(value)` that will be substituted if the property is missing:
```javascript
condition = lewd.object({
    a: lewd(Number).default(42)
});
```
Three things are important to note here. First, setting a default value automatically marks the property as optional. You can override this by calling `.required()` afterwards, essentially voiding the default. Secondly, the default value will still be validated like any other, so make sure it satisfies the corresponding condition. And finally, be aware that using non-primitive default values can lead to [unexpected behaviour](./FAQ#why-do-my-default-values-behave-strangely).

#### Template data
When a missing or unexpected key is found the message template can access its name via `${key}`.

## lewd.unique
Ensures that a value is an array and does not contain duplicate values.
```javascript
condition = lewd.unique();
condition([1, '1']);  // validates successfully
condition([1, 1]);    // fails
```
This condition will ignore any objects or arrays it encounters, so `lewd.unique()([1], [1])` will validate since it is essentially treated as an empty array. 

#### Template data
When a value is not unique the message template can access it via `${duplicate}` (and in human-readable form via `${duplicateStr}`).
