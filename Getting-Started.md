# Getting Started

In most cases you will want to define objects with properties, some of which will be optional, and arrays. You can express these structures in lewd like this:
```javascript
var lewd = require('lewd');
var validator = lewd({
    name: String,
    age: Number,
    sex: lewd('male', 'female')
}, { optional: ['sex', 'age'] });

try {
} catch (e) {
    if (e instanceof lewd.ConditionValidationExample
}
```
