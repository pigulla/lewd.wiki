# Examples

For illustrative purposes we have compiled a few more complex examples.

### Example: Log Messages
```javascript
lewd([{
    timestamp: lewd.isoDateTime(),
    level: lewd('verbose', 'info', 'warning', 'error'),
    message: String
}]);
```

Validates the following JSON data:
```javascript
[
    { "timestamp": "2014-05-27T20:37:52.630Z", "level": "warn", "message": "Disk is full" },
    { "timestamp": "2014-05-27T20:37:32.190Z", "level": "info", "message": "System is online" }
]
```

***

### Example: Address
```javascript
lewd.object({
    firstName: String,
    lastName: String,
    title: lewd('Mr', 'Mrs'),
    dob: lewd.isoDateTime(),
    city: String,
    zip: lewd.all(Number, lewd.range({ min: 1000, max: 99999 })),
    street: String
}, { 
    byDefault: 'optional',
    required: ['firstName', 'lastName']
});
```
Validates the following JSON data:
```javascript
{
    "firstName": "Foo",
    "lastName": "Bar",
    "title": "Mr",
    "zip": 12345
}
```
You can not use lewd to validate that an entry either contains both `zip` and `city` or neither, this must be handled by your application.

***

### Example: Book
For clarity we split the definition up into smaller parts:
```javascript
var positiveInt = lewd.all(lewd.integer(), lewd.range({ min: 1 })),
    chapter = lewd.object({
        title: String,
        pages: positiveInt,
        footnotes: [{
            id: positiveInt,
            text: String
        }]
    }, { optional: ['footnotes'] });

var book = lewd.object({
    title: String,
    price: lewd.all(Number, lewd.range({ min: 0 })),
    hasIndex: Boolean,
    chapters: lewd.all([chapter], lewd.len({ min: 2 }))
}, {
    optional: ['price']
})
```
Does not validate the following JSON data because there are too few chapters:
```javascript
{
    "title": "lewd for hackers",
    "hasIndex": true,
    "chapters": [
        {
            "title": "Introduction",
            "pages": 4
        }, {
            "title": "First Steps",
            "pages": 7,
            "footnotes": [
                { "id": 1, "text": "..." },
                { "id": 21, "text": "..." }
            ]
        }
    ]
}
```
