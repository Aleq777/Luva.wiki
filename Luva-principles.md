# 1. Safe coding
Luva provides restrictive type checking with inheritance.
With help of intelisense and [LuaLS](), the programmer should always know
what type is the variable.

> [!WARNING]
> Type checking has a significant impact on code performance.
> If you want your code to be as fast as possible, then:
> 1. Use [pseudo-async]()
> 2. Disable auto type checking in [`Config.lua`]()
> 3. Use [Luva lite]() (coming soon)

Also, Luva provides secured constants, methods, read-onlys, getter/setters,
so user won't be able to modify them in an unexpected way.

Luva will throw errors when it will detect any kind of
prohibited behaviours.


> [!NOTE]
> In Luva, much better is to get an error than no error and get
> a bad result

# 2. Inter-environmental versatility
Luva has to be able to run on standard `.lua` file and standard
Lua interpreter.
So, it can run on any environment that has [metatables]() and [`dofile`]().


# 3. Lua forward-compatibility
Luva project written in Lua 5.1 will run on Lua 5.4 without any changes.
It comes with some compromises, so you can disable it in [`Config.lua`]().

> [!IMPORTANT]
> The most important Luva change is `table.pack` and `table.unpack` in Lua 5.1
> and `getfenv`/`setfenv` have been disabled

# 4. Keyword-like functions
On [sidebar]() you will find the list of all current Luva keywords.
They give more possibilities to write code without depending on object-properties.

# 5. Unite scripts
All scripts made with Luva framework should be compatible with each other.

> [!CAUTION]
> Other projects should have the same settings in [`Config.lua`]() to sustain compatibility.