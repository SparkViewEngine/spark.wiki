## `<set>`
Assigns an expression to a variable.
```html
<set x="a" y="b" />
```
Results in C#:
```csharp
x = a;
y = b;
```
This is arguably the least interesting element in the entire Spark library. But if it wasn't there you'd probably have to escape assignments into code fragments like `#x = a;`. So there you go.
