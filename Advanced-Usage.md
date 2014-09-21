# Advanced Usage

## Reusing conditions
Oftentimes you need to validate data structures that appear time and time again. For instance, consider the following scenario:
```javascript
parents = lewd({
    father: { name: String, age: Number },
    mother: { name: String, age: Number },
    children: [{ name: String, age: Number }]
});
```
In this case the definition of a person is redundant and if you need to make changes you need to do it in three places. Instead, factor out that definition and reuse it:
```javascript
person = lewd({ name: String, age: Number });
family = lewd({
    father: person,
    mother: person,
    children: [person]
});
```
This pattern allows you to define reoccurring conditions in one place and use them wherever and how often you need.

---

## Named Conditions
Usually you only need to hold on to the topmost condition. However, in some circumstances it may be necessary to change properties of a nested condition. One way of doing this is explicitly assigning the condition to a variable as shown in the section above:
```javascript
age = lewd.optional(Number);
person = lewd({
    name: String,
    age: age
});

// make the property required under certain conditions
age.required();
```

Alternatively you can give the condition a name via the `as` function and retrieve it by that later on:
```javascript
person = lewd({
    name: String,
    age: lewd(Number).optional().as('age')
});

// and access it like so
person.get('age').required();
``` 
In the example above the condition happens to have the same name as the property it was describing. There was no necessity for that, you can give it any name you want and the `get` function simply returns the first matching condition it finds (or `null` if there is no match).
In fact, the name doesn't even need to be unique. If you have more than one with the same name you can use `find` to retrieve all of them:

```javascript```
person = lewd({
    firstname: lewd(String).as('name'),
    lastname: lewd(String).as('name'),
    age: Number
});
nameConditions = person.find('name');  // returns an array of conditions
```

#### Using `get` and `find`
Please keep in mind that you should not use `get` unless you are sure the name only matches one condition. The `get` function will simply return the first found match which, depending on how the conditions are created, could be any of the matching ones.

Also, the conditions `find` returns are distinct, i.e. they are free of duplicates:
```javascript
number = lewd(Number).as('myCondition');
condition = lewd({
    a: number,
    b: number
});

// this will return an array with only one entry
condition.find('myCondition');
```

#### Example
A real-world example where the feature described above comes in very handy is the definition of data structures for REST entities. When manipulating an entity you typically want the `id` field to be present, whereas you do not want it to be set when creating one:
```javascript
entityCondition = lewd({
    id: lewd.integer().as('id-prop'),
    name: String
});

// validate data for creating a new entity
entityCondition.get('id-prop').forbidden();
entityCondition(data);

// validate data for updating an existing entity
entityCondition.get('id-prop').required();
entityCondition(data);
```

---

## Validating related values
In practice it is oftentimes not sufficient to only validate an object's properties individually but look at them in combination instead. There is no built-in mechanism for this in lewd but you can easily implement it using [custom conditions](./Custom-Conditions):
```javascript
condition = lewd.all({
    min: Number,
    max: Number
}, function (value) {
    return value.min <= value.max ? 'min must be smaller than max' : true;
});
```
In order for this to function properly you should make sure the value you are validating meets all the implicit assumptions your custom function makes. In the case above, the first condition ensures that `value` actually has a `min` and `max` property and that both are numbers.

---

## Locking down conditions
Occasionally you may want to ensure a condition is not being changed after it was created, for instance if you define it in a separate module that you use from multiple files in your application. To do that you can use the `lock` method:

```javascript
post = lewd({
    id: Number,
    text: String
}).lock();

post.allOptional(); // throws a ConditionLockedException
```
The lock state is final and can not be undone. Also, it is applied recursively to all its nested conditions so beware of any side effects that may have when you [reuse conditions](./Advanced-Usage#user-content-reusing-conditions).
