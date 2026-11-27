# . Type comparation

Operators:

- [typeof](#typeof)
<!-- - [typesof](#typesof) -->
<!-- - [baseof](#baseof) -->
<!-- - [originof](#originof) -->
- [kindof](#kindof)
- [param](#param)
- [as](#as)

Methods:

- [Extends](#extends)
<!-- - [Implements](#implements) -->

## 1. Operators

<h3 id="typeof">1.1. typeof</h3>

```lua
---@param x any
---@return Luva.Type|type
---@nodiscard
function typeof (x) end
```

Returns the type of variable/value.
If it's scalar (Lua), it will return
a string (just like [type](https://www.lua.org/manual/5.1/manual.html#pdf-type)). Otherwise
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

**Warning!**\
If you check some type, it will always
return `"table"` or `"string"`

```lua
typeof (Human) -- "table"
typeof ("number") -- "string"
```

<!--
### <h3 id="typesof">1.2. typesof</h3>
```ts
function typesof (x: any): (Luva.Type|string)[] {}
```
Returns all types (inherited etc) as an array.
It may be not the fastest way, as it generates
that list by checking each reference to a type.

If you are looking for a way to check, if a
variable extends some type or implements interface,
use [Extends](#extends) or [Implements](#implements).

```lua
-- we have following hierarchy:
-- Human : Animal : Living : Object
local x = Human("John")
local types = typesof (x) -- Human, Animal, Living, Object, "table"
```

**Warning!**\
`typesof`, just like [typeof](#typeof), will return
`{ Luva.Type }` or self (in an array).
### <h3 id="baseof">1.3. baseof</h3>
```ts
function baseof (x: any): Luva.Type {}
```
Returns a reference to the inherited type.
### <h3 id="originof">1.4. originof</h3> -->

<h3 id="kindof">1.5. kindof</h3>

```lua
---@param x any
---@return Luva.KindsEnum kind
---@nodiscard
function kindof (x) end
```

Returns the [kind]() of something.\
Examples:
```lua
Human = class {}
local mooseMan = Human()
local x = 10

kindof (Human) -- class
kindof (mooseMan) -- instance
kindof (x) -- scalar_lua
```

> [!NOTE]
> `kindof` is used mainly by the Luva engine. Most times, you should use `typeof` and other operators.

<h3 id="param">1.6 param</h3>

```lua
---@param var any
---@param requiredType Luva.Type|type
---@param acceptNil boolean?
function param (var, requiredType, acceptNil) end
```

Asserts that the type of `var` is `requiredType`, else it will throw error.
By default, it prohibits `nil` values, but setting `acceptNil` to `true` will
let you do that.

Examples:
```lua
function Sum(a, b)
    param (a, "number")
    param (b, "number")
    return a + b
end
```

> [!WARNING]
> `param` works only when `Config.FullTypeChecking` is `true`.
> If it's disabled, Luva will simply ignore that.

<h3 id="as">1.7. as</h3>

```lua
---@param data any
---@param newType type|Luva.Type
---@return any newType
---@nodiscard
function as (data, newType) end
```

Converts `data` to a `newType` type. Scalar Lua types have predefined conversions between themselves (excluding `function`, `thread`, `userdata` and `nil`).

> [!CAUTION]
> You have 2 ways of creating a string conversion
> - Conversion `["string"] = function (self)`
> - `:ToString(self)` method override
> 
> Luva, Lua and metatables use __`ToString` method__. Use the string conversion (`as`) only as your own, additional conversion, and use `ToString` as main method. 

Example:

```lua
Human = class {
    ["number"] = function (self) return self.Age end,
    [Animal] = function (self) return Animal.CreateFrom(self) end,
}

local aleq = Human()
print( as(aleq, "number") ) -- prints the age
```

> [!TIP]
> Backward conversions are implicitly defined. For `Human extends Animal`, cast `as(someHuman, Animal)` doesn't need a definition but you can override it to change it's behaviour.

## 2. Methods

### <h3 id="extends">2.1. Extends</h3>
```lua
---@cast instance Luva.Object
---@param self Luva.Object
---@param typeT Luva.Type
---@return boolean
---@nodiscard
function instance.Extends(self, typeT) end
```
If the `instance` of some type extends `typeT`, returns `true`, otherwise `false`.

> [!NOTE]
> `Extends` will search through the whole inheritance tree (excluding Object unless it inherits it directly), so `Car : Vehicle : Thing : Object`, `Car():Extends(Thing)` will return true.

> [!CAUTION]
> All Luva objects extend [Luva.Object](). Using `x:Extends(Object)` will return `true` ONLY when it directly inherits it. Any higher type will return `false`.\
> Considering `Human : Animal : Object`, `Animal():Extends(Object)` is true, `Human():Extends(Object)` is false.

Examples:
```lua
Animal = class { extends = Object } -- even without explicit inheritance it will inherit Object
local moose = Animal()
moose:Extends(Object) -- true

Human = class { extends = Animal } -- yes, humans are animals by biology definition
local mooseMan = Human()
mooseMan:Extends(Animal) -- true
mooseMan:Extends(Object) -- false, because it isn't direct for Object case
```

<!-- ### <h3 id="implements">2.2. Implements</h3> -->
