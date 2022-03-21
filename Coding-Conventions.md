The coding convention helps create a consistent look for the code. Readers will understand the code more quickly and it facilitates copying, changing and maintaining the code.

## Naming Conventions

In this project, we use several naming conventions.

> Be aware that `protected` elements are treated the same way as `public` elements

### Pascal Case

Always use pascal casing ("PascalCasing") when naming `classes`, `structs`, `properties` and `methods`.

```cs
public class MyClass { }

public struct MyStruct { }

public int MyInteger { get; set; }

private void MyMethod() { }
```

### Camel Case

Always use camel casing ("camelCasing") when naming `private fields` and `method parameters`.

```cs
public class MyClass
{
    private bool myBoolean;

    public void MyMethod(int myParameter) { }
}
```

## Layout Conventions

A good layout uses formatting to emphasize the structure of your code and makes the code easier to read.

* Use four-character indents and save TABs as spaces.
* Write only one statement per line.
* Write only one declaration per line.
* Continuation lines should be indented one time only.
```cs
var myObject = new MyClass(0,
    40.0f,
    "text");
```
* Use parentheses to make clauses in an expression apparent, as shown in the following code:
```cs
if((value1 > value2) && (value1 > value3))
{
    // Block of code to execute if the condition is true
}
```

## Commenting Conventions

* Place the comment on a separate line, not at the end of a line of code!
* Begin comment text with an uppercase letter.
* Insert one space between the comment delimiter (//) and the comment text, as shown in the following example:
```cs
// This is a comment
// This is another comment
// You can also
// break the lines like this
// if you want!
```
* Don't create formatted bl9ocks of asterisks around comments.
* Ensure all public members have the necessary XML comments providing appropriate descriptions about their behaviour. Use `<summary>`:
```cs
/// <summary>
/// This method prints a message in the middle of the screen!
/// </summary>
/// <param name="message">The message</param>
/// <param name="color">Message color</param>
/// <param name="bold">Is the message text in bold?</param>
public void PrintMessage(string message, Color color, bool bold)
{
    // Implementation
}
```