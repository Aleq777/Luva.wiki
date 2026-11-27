
# Matching operators

<h2 id="switch">switch</h2>

```lua
---@generic TValue
---@param value TValue
---@param switchBody SwitchBody<TValue>
---@return any?
function switch (value, switchBody) end

--- Switch body example
---@type SwitchBody<TValue>
{
    [TValue]: function () end,
    [TValue]: function () end,
    ...
    default = function () end
}
```

Switch, as in many other languages, lets you compare one value to many other values without the need to write many `if else`'s. <br />
Here, switch is mainly used for actions - they may return something, but they don't need to.

> [!NOTE]
> For now, Luva `switch` doesn't support patterns like [C#](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/selection-statements#the-switch-statement) or Kotlin, but it is planned in the future.

### Without switch

```lua
local myGrade = 4 -- scale 1 to 6, where 6 is the best

if myGrade == 1 then print "Worst"
elseif myGrade == 2 then print "Nearly worst"
elseif myGrade == 3 then print "Decent"
elseif myGrade == 4 then print "Good"
elseif myGrade == 5 then print "Very well"
elseif myGrade == 6 then print "Excellent!"
else print "Unknown grade :(" end
```

### With switch

```lua
local myGrade = 4 -- scale 1 to 6, where 6 is the best

switch (myGrade, {
    [1] = function () print "Worst" end,
    [2] = function () print "Nearly worst" end,
    [3] = function () print "Decent" end,
    [4] = function () print "Good" end,
    [5] = function () print "Very well" end,
    [6] = function () print "Excellent!" end,
    default = function () print "Unknown grade :(" end
})
```

### Returning with switch

```lua
local entityEnters = "player" -- example

local entityEntered = switch (entityEnters, {
    ["player"] = function ()
        print "Player has entered! Welcome!"
        return "p"
    end,

    ["monster"] = function ()
        print "Monster nearby! Fight!"
        return "m"
    end,

    default = function ()
        print "Unknown entered!!! Do something!!!!"
        return "u"
    end
})
```

<h6>For simple returns, use <a href="#match">match</a></h6>

> [!IMPORTANT]
> `switch` is more readable and easier to maintain, but it is slower, beacuse it's a table of functions, not like in other languages loop with jump instructions. If you want to focus on speed, use `if elseif else`.

<h2 id="match">match</h2>

```lua
---@generic TValue
---@param value TValue
---@param matchBody MatchBody<TValue>
---@return any
---@nodiscard
function match (value, matchBody) end

--- Match body example
---@type MatchBody<TValue>
{
    [TValue]: value1,
    [TValue]: value2,
    ...
    default = value_default
}
```

Match returns a new value based on the compared one. It is more recommended to use `match` than `if return elseif return else return` - readability, no reapating etc.

Why use `match` and not just associative/hash table?

<h3 id="asoc_table">Asoc. table</h3>

```lua
local myVal = 20
local newValOne = {
    [5] = "low",
    [10] = "mid",
    [15] = "high"
}[myVal] -- nil, beacuse any other value isn't handled
```

### Asoc. table with `if` statement

```lua
local myVal = 20

local newVal = {
    [5] = "low",
    [10] = "mid",
    [15] = "high"
}[myVal]

if newVal == nil then
    newVal = "out"
end
```

This one works, but is longer.

### Using match

```lua
local myVal = 20

local newVal = match (myVal, {
    [10] = "low",
    [15] = "mid",
    [20] = "high",
    default = "out"
})
```

<h2 id="default_case">default case</h2>

Default case is just a string `default` in both switch and match bodies.

```lua
switch (any, {
    ...
    default = function () end -- executed, when no other case matched
})

_ = match (any, {
    ...
    default = any -- returned, when no other case matched
})
```

> [!CAUTION]
> Do not pass `value` as string of `"default"` to switch nor match. It will result in an error.
> Yes, it is like with `nil` in [associative table](#asoc_table) example. But I think it is much less likely to pass a value of `nil` than `"default"`.

# Value getters

<h2 id="default">default</h2>

```lua
---@param _type Luva.Type|type
---@return any
---@nodiscard
function default (_type) end
```

Returns the default value of a type.

Example:

```lua
dnum = default ("number") -- 0
dstring = default ("string") -- ""
dtable = default ("table") -- {}
dHuman = default (Human) -- invokes the default constructor of Human class
dHuman2 = Human() -- it is the same
```