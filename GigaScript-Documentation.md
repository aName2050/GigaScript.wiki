**File extension:** `.g`

# Syntax
GigaScript has very simple syntax, similar to those of other popular languages.
## Variables

A variable can hold any value supported by GigaScript.

### Declaring Mutable Variables
```gigascript
let varName = value;
```
`varName` can be any name you want, but must follow the following requirements:
- Cannot start with a number
- Must start a **letter** or an **underscore "_"**.
`value` can be any value you want that is supported by GigaScript.
```gigascript
let anotherVar;
```
Mutable variables do not need to have a variable assigned when they are declared.

> [!IMPORTANT]
> All variable declarations must end with a semicolon ";".

### Declaring Constant Variables
```gigascript
const varName = value;
```
`varName` can be any name you want, but must follow the following requirements:
- Cannot start with a number
- Must start a **letter** or an **underscore "_"**.
`value` can be any value you want that is supported by GigaScript.

> [!IMPORTANT]
> Constant variables must have a value when declared.

### Reassigning Mutable Variables
> [!CAUTION]
> Constant variables cannot be reassigned!
```gigascript
varName = newValue
```
> [!NOTE]
> Reassignments shouldn't end with a semicolon ";".

### Accessing Variables
To access a variable, simply reference it using the variable name.

```gigascript
varName
```
`varName` should be the name of your variable. You can use `varName` anywhere in your code. For examples, see [examples](https://github.com/aName2050/GigaScript/wiki/GigaScript#Examples).

## Functions

Functions are very useful when you want to repeat the same task multiple times in different parts of your code.

### Declaring Functions

```gigascript
func funcName(params) {
    *code*
}
```
`funcName` could be any name following these naming rules:
- Cannot start with a number
- Must start a **letter** or an **underscore "_"**.
`params` can be any length of parameters you need passed into your function, or no parameters at all, following the same naming rules as above.

### Calling Functions

```gigascript
funcName(params)
```
`funcName` could be any name following these naming rules:
- Cannot start with a number
- Must start a **letter** or an **underscore "_"**.
`params` can be any length of parameters you need passed into your function, or no parameters at all, following the same naming rules as above.

## Classes

### Declaring a new Class

```gigascript
class ClassName(){
   public publicProp = "this can be any value";
   private privateProp = "this can be any value but can't be accessed outside of the class";

   public publicMethod(params){
      code (See [Functions](https://github.com/aName2050/GigaScript/wiki/GigaScript-Documentation#Functions) for more info on functions.)
   }

   private privateMethod(params){
      code (See [Functions](https://github.com/aName2050/GigaScript/wiki/GigaScript-Documentation#Functions) for more info on functions.)
   }
}
```
`ClassName` can be any name, while still following these naming rules:
- Cannot start with a number
- Must start a **letter** or an **underscore "_"**.
`public` properties and methods can be accessed when a new class instance is created.
`private` properties and methods cannot be accessed when a new class instance is created.

### Creating a new Instance of a Class

```gigascript
let className = new ClassName();
```
`ClassName` is the name of your class.
`new ClassName()` will create a new object containing all the class's public properties and methods.

### Accessing a Class's Public Properties and Methods

1. Create a new instance of the class and set it as the value of any [variable](https://github.com/aName2050/GigaScript/wiki/GigaScript-Documentation#Variables).
```gigascript
let aCoolClass = new ClassName();
```
2. Access the public properties and methods of the class as if you were accessing the properties of an object.
```gigascript
aCoolClass.publicProp
aCoolClass.publicMethod(params)
```

## Conditional Statements
`condition` is where you would check if a condition is true. See [examples](https://github.com/aName2050/GigaScript/wiki/GigaScript-Documentation#Examples).

### If Statement

```gigascript
if(condition) {
   code
}
```

### If-Else Statement

```gigascript
if(condition) {
   code
} else {
   code
}
```

### If-Else If-...-Else Statement

```gigascript
if(condition) {
   code
} else if (other_condition) {
   code
} else {
   code
}
```

> [!TIP]
> You don't need to include an `else` statement in every conditional statement.

# Reserved Tokens
These are tokens reserved for GigaScript that can't be used as the name of classes, functions, or variables.

> [!NOTE]
> You can use any of the reserved tokens when used inside of a string.

## Reserved Keywords

```
let
const
func
class
true
false
undefined
new
null
private
public
if
else
while
for
continue
break
import
export
from
```

> [!CAUTION]
> Using any of these keywords as a class, function, or variable identifier **will** result in an error!

## Reserved Symbols

```
>
<
==
!=
!
&&
||
"
+
-
*
/
%
=
```

# Examples