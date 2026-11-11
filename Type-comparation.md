# . Type comparation

Operators:
- [typeof](#11-typeof)
- [typesof](#12-typesof)
- [baseof](#13-baseof)
- [originof](#14-originof)
- [kindof](#15-kindof)

Methods:
- [Extends](#21-extends)
- [Implements](#22-implements)

## 1. Operators

### 1.1 typeof
```ts
function typeof (x: any): Luva.Type|string {}
```
Returns the type of variable/value.
If it's scalar (Lua), it will return
a string (just like [type]()). Otherwise
it returns a reference to the type.

Example:
```lua
Human = class { }

x = 10
y = Number(20)
z = Human("John")

typeof (x) -- "number"
typeof (y) -- Luva.Number
typeof (z) -- Human
```

### 1.2. typesof

### 1.3. baseof

### 1.4. originof

### 1.5. kindof

## 2. Methods

### 2.1. Extends

### 2.2 Implements
