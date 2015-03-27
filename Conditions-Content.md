# Content Conditions
These conditions take a closer look at the values themselves. They usually require the value to be of a certain type and may implicitly cast the value to that type if needed (which you may or may not want).

## lewd.creditcard
Ensures that a value is a string representing a syntactically valid credit card number. This is a wrapper around [validator.js](https://github.com/chriso/validator.js)'s `isCreditCard` function.
```javascript
condition = lewd.creditcard();
lewd.creditcard()('4716-2210-5188-5662');  // validates successfully
lewd.creditcard()('5398228707871528');     // fails
```

## lewd.email
Ensures that a value is a string representing a syntactically valid email address. This is a wrapper around [validator.js](https://github.com/chriso/validator.js)'s `isEmail` function.
```javascript
lewd.email()('foo@bar.com');  // validates successfully
lewd.email()('email@');       // fails
```

## lewd.fqdn
Ensures that a value is a string representing a syntactically valid fully qualified domain name. This is a wrapper around [validator.js](https://github.com/chriso/validator.js)'s `isFQDN` function.
```javascript
lewd.fqdn()('foo--bar.com'');  // validates successfully
lewd.fqdn()('domain.com/');    // fails
```

## lewd.ip
Ensures that a value is a string representing a syntactically valid v4 or v6 ip address. This is a wrapper around [validator.js](https://github.com/chriso/validator.js)'s `isIP` function.
```javascript
condition = lewd.ip();    // accept either v4 or v6 addresses
condition = lewd.ip(4);   // accept v4 addresses only
condition = lewd.ip(6);   // accept v6 addresses only
lewd.ip(4)('127.0.0.1');  // validates successfully
lewd.ip(6)('127.0.0.1');  // fails
```

## lewd.isbn
Ensures that a value is a string representing a syntactically valid ISBN number. This is a wrapper around [validator.js](https://github.com/chriso/validator.js)'s `isISBN` function.
```javascript
condition = lewd.isbn();         // accept either v10 or v13 number
condition = lewd.isbn(10);       // accept v10 numbers only
condition = lewd.isbn(13);       // accept v13 numbers only
lewd.isbn(10)('3-401-01319-X');  // validates successfully
lewd.isbn(13)('3-8362-2119-5');  // fails
```

## lewd.isin
Ensures that a value is a string representing a syntactically valid ISIN (stock/security identifier). This is a wrapper around [validator.js](https://github.com/chriso/validator.js)'s `isISIN` function.
```javascript
condition = lewd.isin();
condition()('DE000BAY0017');      // validates successfully
condition()('5398228707871528');  // fails
```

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

## lewd.url
Ensures that a value is a string representing a syntactically valid URL. This is a wrapper around [validator.js](https://github.com/chriso/validator.js)'s `isURL` function. Check their documentation for the available options.
```javascript
options = { protocols: ['telnet'] };
lewd.url(options)('telnet://www.example.com');  // validates successfully
lewd.url(options)('http://www.example.com');    // fails
```

## lewd.uuid
Ensures that a value is a string representing a syntactically valid UUID. This is a wrapper around [validator.js](https://github.com/chriso/validator.js)'s `isUUID` function.
```javascript
condition = lewd.uuid();       // accept any UUID
condition = lewd.uuid('all');  // accept any UUID
condition = lewd.uuid(3);      // accept v3 UUIDs only
condition = lewd.uuid(4);      // accept v4 UUIDs only
condition = lewd.uuid(5);      // accept v5 UUIDs only

lewd.uuid()('A987FBC9-4BED-3078-CF07-9141BA07C9F3');  // validates successfully
lewd.uuid()('hello world');                           // fails
```
