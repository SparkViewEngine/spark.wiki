## `<if>`
Forms a part of an `if/elseif/else` conditional structure.
```html
<if condition="x">anyXml</if>
```
Results in C#:
```csharp
if(x)
{
  //anyXml-generated-code
}
```
Material in an `<if>` element will only render if the condition evaluates to `true`.
```html
Alias: <test if="">
```