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

Always use camel casing ("camelCasing") when naming `private` fields and method parameters.

```cs
public class MyClass
{
    private bool myBoolean;

    public void MyMethod(int myParameter) { }
}
```
