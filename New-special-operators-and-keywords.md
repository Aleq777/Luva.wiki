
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

```

<h6>For simple returns, use match</h6>

> [!IMPORTANT]
> `switch` is more readable and easier to maintain, but it is slower, beacuse it's a table of functions, not like in other languages loop with jump instructions. If you want to focus on speed, use `if elseif else`.

<h2 id="match">match</h2>

```lua

```

<h2 id="default_case">default case</h2>


```lua

```

# Value getters

<h2 id="default">default</h2>

```lua

```