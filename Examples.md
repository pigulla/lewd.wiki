# Examples

For illustrative purposes we have compiled a few more complex examples.

### Example: Log Messages
```javascript
lewd([
    timestamp: lewd.isoDateTime(),
    level: lewd('verbose', 'info', 'warning', 'error'),
    message: String
]);
```

Validates the following JSON data:
```javascript
[
    { "timestamp": "2014-05-27T20:37:52.630Z", "level": "warn", "message": "Disk is full" },
    { "timestamp": "2014-05-27T20:37:32.190Z", "level": "info", "message": "System is online" }
]
```

***

### Example: Address Book Entry
```javascript
lewd.object({
    firstName: lewd.required(String),
    lastName: lewd.required(String),
    title: lewd('Mr', 'Mrs'),
    dob: lewd.isoDateTime(),
    city: String,
    zip: lewd.all(Number, lewd.range({ min: 1000, max: 99999 }))
}, { 
    byDefault: 'optional'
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

***

### Example: Book
```javascript
var positiveInt = lewd.all(lewd.integer(), lewd.range({ min: 1 }));
lewd({
    title: String,
    price: lewd.optional(lewd.all(Number, lewd.range({ min: 0 }))),
    hasIndex: Boolean,
    chapters: [lewd({
        title: String,
        pages: positiveInt,
        footnotes: lewd.optional([{
            id: positiveInt,
            text: String
        }])
    })]
})
```
Validates the following JSON data:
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
