# Type comparation

Operators:
- [typeof](#typeof)
- [typesof]()
- [baseof]()
- [originof]()
- [kindof]()

Methods:
- [Extends]()
- [Implements]()

## Operators

### typeof {#typeof}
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

### typesof {#typesof}

### baseof {#baseof}

### originof {#originof}

### kindof {#kindof}

## Methods

### Extends

### Implements
