# Coercion
Sometimes you don't want to be quite so strict on your validation constraints, for instance because you need to be backward compatible or because you really don't care that a value is *exactly* right as long as you can continue working with it. In these circumstances lewd's coercion feature can help you.

"coercion" in this context means taking the input and transforming into into some other value, oftentimes changing its data type in the process. While in theory you can perform any transformation you can think of it is considered good practice not to hide too much magic inside a validation framework.

### Conditions that support coercion
The following condition come with coercion support:

 - [`lewd.Boolean`](./Conditions-Type#lewdboolean)
 - [`lewd.Number`](./Conditions-Type#lewdnumber)
 - [`lewd.String`](./Conditions-Type#lewdstring)
 - [`lewd.integer`](./Conditions-Special#lewdinteger)
 - [`lewd.isoDateTime`](./Conditions-Special#lewdisodatetime)

Please take a look at each individual condition's description for more details

### Enabling coercion
To enable coercion for a condition simply call `.coerce()`:
```javascript
var coercingCondition = lewd(Boolean).coerce();
```
Keep in mind that not all conditions support coercion.
