# Type Conditions
The expected type of all type conditions are available within the message template via `${type}`, e.g. `lewd(Number).because('expected was: ${type}')`.

## lewd.any
Ensure that a value is JSON-serializable, i.e. it is an boolean, number, string, null or arrays or objects thereof. If the value is an object or array, its contents are checked recursively.

```javascript
lewd.any()('hey');          // validates successfully
lewd.any()(/foo/);          // fails
lewd.any()([1, 2, /foo/]);  // fails
```

If you do not need the value to be a proper "JSON value", use [lewd.undefined](./Conditions-Type#lewdundefined) instead.

## lewd.Array
Ensure that a value is an array.

```javascript
lewd.Array()([1, 2, 3]);  // validates successfully
lewd.Array()(42);         // fails
```    
Do not confuse this condition with `lewd.array` in lower case. This condition does nothing but a simple type check whereas `lewd.array` also validates the content, i.e. the individual array elements.

## lewd.Boolean
Ensure that a value is of type `boolean`.

```javascript
lewd.Boolean()(true);  // validates successfully
lewd.Boolean()(42);    // fails
```
##### Coercion
This condition supports coercion. When enabled it will cast the input value to a boolean.

## lewd.null
Ensure that a value is `null`.

```javascript
lewd.null()(null);  // validates successfully
lewd.null()('');    // fails
```

## lewd.Number
Ensure that a value is of type `number`.

```javascript
lewd.Number()(42.13);  // validates successfully
lewd.Number()('42');   // fails
```

## lewd.Object
Ensure that a value is of type `object`. 

```javascript
lewd.Object()({});          // validates successfully
lewd.Object()(null);        // fails
lewd.Object()(new Date());  // fails (not a plain object)
```
    
Keep in mind that this condition only accepts plain JavaScript objects, i.e. objects created via the `Object` constructor (as is the case with objects created from deserialized JSON data).

Do not confuse this condition with `lewd.object` in lower case. This condition does nothing but a simple type check whereas `lewd.object` also validates the content, i.e. the properties and their values.

## lewd.String
Ensure that a value is of type `string`.

```javascript
lewd.String()('hello');  // validates successfully
lewd.String()(42);       // fails
```
##### Coercion
This condition supports coercion. When enabled it will cast the input value to a string.
 
## lewd.undefined
An "accept anything" condition that never refutes a value.

```javascript
lewd.undefined()('hey');  // validates successfully
lewd.undefined()(null);   // validates successfully
```

This condition is useful if you want to want to make sure an object has a specific key but don't care about its value:

```javascript
lewd({ myKey: undefined });
```

This condition is also available as `lewd.ignore()`.
