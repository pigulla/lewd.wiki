# Logical Conditions
If no conditions are specified, `all`, `some` and `none` will accept any value. E.g., `lewd.all()` will _never_ fail, no matter what input it receives.

## lewd.all
Validates that a value is not refused by at least one of the given conditions.
```javascript
// checks if a value starts and ends with an 'x'
condition = lewd.all(/^x/, /x$/);
condition('xox');  // validates successfully
condition('x!');   // fails
```

## lewd.none
Validates that a value is refused by all of the given conditions.
```javascript
// checks if a value is neither a number nor a boolean
condition = lewd.none(Number, Boolean);
condition('42');  // validates successfully
condition(42);    // fails
```

## lewd.not
Validates that a value does not pass the given condition.
```javascript
// check if a value is not a number
condition = lewd.not(Number);
condition('x');  // validates successfully
condition(42);   // fails
```

## lewd.some
Validates that a value is not refused by all of the given conditions.
```javascript
// checks if a value is either a number, string or null
condition = lewd.some(Number, String, null);
condition('x');    // validates successfully
condition(false);  // fails
```
