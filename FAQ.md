# FAQ

#### Why not simply use node-validator?
[node-validator](https://github.com/chriso/validator.js) is a great library but it scratches a different itch. It only works with strings, which is great for URLs and query parameters but doesn't really help you validating the JSON payload of your run-of-the-mill AJAX request.

#### How can I do asynchronous validation?
You can't. lewd is meant to do syntactic validation of your data, which can practically always be done synchronously. Support of asynchronous conditions is something I would like to add at some point, but there are no concrete plans as of now.

#### Can conditions coerce values?
No, they can not - yet. This certainly is a useful feature and I am hoping to add it in one of the next releases. 

#### Can I use lewd in a browser environment?
No, lewd is currently only available as a Node.JS module. I'm not aware of any technical limitation that would prevent it from running in a browser, I simply haven't gotten around to setting up the build process yet.

#### Are recursive definitions supported?
No, and they probably never will be. If you have documents of that complexity you should probably take a look at [json-schema](http://json-schema.org/).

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
