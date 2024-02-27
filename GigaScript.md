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
> [!IMPORTANT]
> Constant variables cannot be reassigned!
```gigascript
varName = newValue
```
> [!NOTE]
> Reassignments shouldn't end with a semicolon ";".

# Reserved Keywords

These are reserved keywords in GigaScript that cannot be the names of any class, function, or variable.

- `let`
- `const`
- `func`
- `class`
- `true`
- `false`
- `undefined`
- `new`
- `null`
- `private`
- `public`
- `if`
- `else`
- `while`
- `for`
- `continue`
- `break`
- `import`
- `export`
- `from`

> [!CAUTION]
> Using any of these keywords as a class, function, or variable identifier **will** result in an error!

# Examples