# Value Expressions

## Constants
Constants can be:
- **Integers** (-5, 1, 10)
- Single precision **Floats** (5.0, -3.2)
>Unity uses single-precision floats, so we cater to them.
- **Strings**
>Strings use *double quotes*: `"This is a string."` 'This is not a string'
- **Symbols**
>Symbols are essentially strings that don't require quotes. A symbol is any sequence of letters and digits that starts with a lower-case letter (see the section on Variables); or any sequence of operator characters (e.g., =, <, <=, etc.).

>N.B. Symbols are interned in a hash table, so they're compared in constant time, while strings require linear time.

## Named Entities
The general mechanism for referring to other kinds of objects that have names. These are:
- `$globalVariable`
> Denotes a global variable (see below).
- `$typeName`
> Denotes a type name for one of the underlying CLR/Mono/Unity types. $String denotes the CLR/Mono string datatype; $GameObject denotes Unity's GameObject type, etc.
- `$gameObjectName`
> Refers to a Unity GameObject named gameObjectName. Note that this is resolved at compile time for efficiency, so it can only directly access GameObjects that exist at compile time.

## Variables
Following Prolog and ASP, variables can be named as any sequence of letters, digits, or underscores (_) that starts with a capital letter or an underscore.
> Thus, `Foo`, `FOO`, `_Foo`, and `_foo` are all variables; but `foo` is a symbol.

### Global Variables
These implement the equivalent of global variables in other programming languages. The can be read by saying `$name`, and can be written to using `set_global(name, newValue)`.
> Note that the *name* should not be prefixed by $.

Three global variables are built in to BotL and are automatically set whenever C# calls an `IsTrue()` method:
- `$this`
> Set to the UnityComponent on which the `IsTrue` method is called.
- `$gameObject`
> Set to the GameObject on which `IsTrue` is called, or if `IsTrue` is called on a Component, then on its GameObject.
- `$time`
> Set to Unity's `Time.time`.

In BotL, new global's can be declared with `global name=initial_value`. This declaration needs to come before the first use of the variable, and `name` should not be prepended with `$`.

## Function Calls

## C# Member References