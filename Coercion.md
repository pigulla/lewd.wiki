# Coercion
Sometimes you don't want to be quite so strict on your validation constraints, for instance because you need to be backward compatible or because you really don't care that a value is *exactly* right as long as you can continue working with it. In these circumstances lewd's coercion feature can help you.

"coercion" in this context means taking the input and transforming into into some other value, oftentimes changing its data type in the process. 

### Conditions that support coercion
The following condition come with coercion support:

 - [`lewd.Boolean`](./Conditions-Type#lewdboolean)
 - [`lewd.String`](./Conditions-Type#lewdstring)
 - [`lewd.integer`](./Conditions-Special#lewdinteger)
 - [`lewd.isoDateTime`](./Conditions-Special#lewdisodatetime)

Please take a look at each individual condition's description for more details

### Enabling coercion
To enable coercion for a condition simply call `.coerce()`:
```javascript
var coercingCondition = lewd(Boolean).coerce();
```
Keep in mind that not all conditions support coercion and will throw an exception if you try to use them anyway.

### Order matters with coercion
Unlike other conditions, those that do coercion manipulate the data they operate on. An important implication of this is that now the order in which conditions are evaluated matters. Consider the following example:
```javascript
var cond1 = lewd.all(lewd.unique, [lewd.integer().coerce()]),
    cond2 = lewd.all([lewd.integer().coerce()], lewd.unique);
    
cond1([42.13, 42]);  // validates
cond2([42.13, 42]);  // fails
```
In the first case, the array is checked for uniqueness *before* its elements are transformed into integers. In the second case the check is done afterwards.

### A word of caution
Be careful when using coercion. The whole point of lewd is to make sure you have sound data to work with in the first place, coercing a value into something it is not is, in a sense, putting the cart before the horse. This is why only a few built-in conditions support coercion, specifically those where it can be done safely.

Generally speaking, coercion should only be used on values you know are valid to convert them into something more convenient - [`lewd.isoDateTime`](./Conditions-Special#lewdisodatetime) is a good example of this. It is because of this reasoning that there is no string-to-number coercion for the `lewd.Number` condition, the key question being "what constitutes a valid number"? Is `"+42"` valid even though it could not be the result of a JavaScript number-to-string conversion (which would drop the plus sign)? What about `"1.7e3"` or `"100,42"`? It was a deliberate decision not to do this.

That being said, there are many good reasons to use coercion and you can oftentimes simplify your application logic by having these conversion happen behind the curtains. While in theory you can perform any transformation you can think of it is considered good practice not to hide too much magic inside a validation library. Use your best judgement.
