## `<var />`
Declares a local variables and it's initialization expression.
```html
<var x="a" y="b"/>
```
Results in C#:
```csharp
var x = a;
var y = b;
```
#### with `type=""`
```html
<var x="a" y="b" type="T"/>
```
Results in C#:
```csharp
T x = a;
T y = b;
```