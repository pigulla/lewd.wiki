# FAQ

#### Why not simply use validator.js?
[validator.js](https://github.com/chriso/validator.js) is a great library but it scratches a different itch. It only works with strings, which is great for URLs and query parameters but doesn't really help you validating the JSON payload of your run-of-the-mill AJAX request. However, lewd comes with condition wrappers for many of validator's validation functions so you get the best of both worlds. 

---

#### How can I do asynchronous validation?
You can't. lewd is meant to do syntactic validation of your data, which can practically always be done synchronously. Support of asynchronous conditions is something I would like to add at some point, but there are no concrete plans as of now.

---

#### lewd errors don't say *where* a problem occurred!
The exception that is thrown contains that information, but it's `message` property, which is what is shown in the console, doesn't. In other words:

```javascript
lewd({ x: Number })({ x: 'not a number' });
// outputs "ConditionViolationException: must be of type number"

try {
    lewd({ x: Number })({ x: 'not a number' });
} catch (e) {
    // access the location via e.path or e.pathStr
}
```

For more details see the [handling validation failures](./Getting-Started#handling-validation-failures) section.

---

#### Can I use lewd in a browser environment?
As of 0.6.0, experimental browser support is available in the `dist` folder as a [UMD](https://github.com/umdjs/umd) module. Beware, though, that the browser builds are not yet run against our test suite, only the Node.JS source is (hence the "experimental").

---

#### Are recursive definitions supported?
No, and they probably never will be. If you have documents of that complexity you should probably take a look at [json-schema](http://json-schema.org/).

---

#### lewd() with an object and options doesn't work!
If you are trying to do something like this:
```javascript
lewd({ x: Number, y: String }, { byDefault: 'optional' });
```
lewd will not interpret the second argument as options to the first but as two independent conditions (which is why you can write `lewd(String, Number)` to match either a string or a number).
What you will have to do is use the `object` condition explicitly:
```javascript
lewd.object({ x: Number, y: String }, { byDefault: 'optional' });
```