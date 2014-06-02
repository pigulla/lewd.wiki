# Specialized Conditions

## lewd.integer
Ensures that a value is an integer. Since there is no actual integer data type in JavaScript this condition instead checks if the value is a number and (when cast to a string) matches the regular expression `^-?\d+$`.
```javascript
condition = lewd.integer();
condition(13);     // validates successfully
condition(-17.0);  // validates successfully
condition(42.01);  // fails
```
##### Coercion
This condition supports coercion. When enabled it will round numbers to integers and convert strings that match the regular expression `^-?\d+$` to numbers.

## lewd.isoDateTime
Ensures that a value is a string in [ISO 8601 extended format](http://en.wikipedia.org/wiki/ISO_8601) that is parsable by the `Date.parse` method.
```javascript
condition = lewd.isoDateTime();
condition('2014-01-22T00:00:00.000Z');  // validates successfully
condition('2014-01-22T25:00:00.000Z');  // fails (invalid hour part)
```
##### Coercion
This condition supports coercion. When enabled it will convert the input value to a `Date` object.
