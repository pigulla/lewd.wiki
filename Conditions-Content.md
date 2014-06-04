# Content Conditions
These conditions take a closer look at the values themselves. They usually require the value to be of a certain type and may implicitly cast the value to that type if needed (which you may or may not want).

## lewd.len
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

#### Template data
The config options are also available within the message template, e.g. via `${max}`.

## lewd.literal
Ensures that a value matches the specified value *exactly*. The comparison is made using the `===` operator so be careful when using this with numbers.
```javascript
condition = lewd.literal('42');
condition('42');   // validates successfully
condition(42);     // fails (it's a number, not a string)
condition(' 42');  // fails (has a preceding whitespace)
```
This condition only accepts primitive values, i.e. strings, numbers, booleans and null.

#### Template data
When a value does not match the message template can access the expected value via `${literal}` (and in human-readable form via `${literalStr}`).

## lewd.range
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

#### Template data
The config options are also available within the message template, e.g. via `${max}`.

## lewd.regex
Ensures that a value matches a given regular expression.
```javascript
condition = lewd.regex(/^[A-Z]/);
condition('Hello!');  // validates successfully
condition('hello!');  // fails
```
Remember that any value validated by this condition will automatically be cast to a string. Thus, it only really makes sense to be used on strings and possibly numbers.

#### Template data
The regular expression is available within the message template via `${regex}`.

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
