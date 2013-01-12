## `<test>`
Forms a part of an `if/elseif/else` conditional structure.
```html
<test if="x">anyXml</test>
```
Results in C#:
```csharp
if(x)
{
  //anyXml-generated-code
}
```
Material in a test element will only render if the condition evaluates to true.
```html
Alias: <if condition="">
```
