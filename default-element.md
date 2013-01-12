## `<default />`

Declares local variables if a symbol of a given name is not known to be in scope.

```html
<default x="a" y="b"/>
```
Results in C#:
```csharp
var x = a;
var y = b;
```
If a symbol `x` or `y` is known to exist in scope as a local variable, or already declared in `viewdata` or global property, the line declaring the variable will not be generated.

#### with `type=""`

```html
<default x="a" y="b" type="T"/>
```
Results in C#:
```csharp
T x = a;
T y = b;
```