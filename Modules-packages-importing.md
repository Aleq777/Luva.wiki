

<h1 id="import">Importing function</h1>

```lua
---@param path string Example: "FolderA.FolderB.MyFile"
function import (path) end
```

This function let's you import any file, module-saving included. The order of imports doesn't matter as long as it's on the top of the file. <br />
This function uses `dofile`. If you want to change it - you need to change [`Program.lua`](../blob/Official/Program.lua) (entry file) and [`base.lua`](../blobl/Official/Luva/Luva/base.lua) (`import` definition). <br />
All required components for Luva are already imported (in `Program.lua` which imports `Main.lua`, so you don't have to do anything).

Example:

```txt
YourProject
| Luva/
| Main.lua
| Program.lua
| Item.lua
| Phone.lua
```

<h6>Yes, I wrote that myself, still no AI used.</h6>

<h3><code>Item.lua</code></h3>

```lua
---@class Item : Luva.Object
Item = class { }
```

<h3><code>Phone.lua</code></h3>

```lua
import "Item"

---@class Phone : Item
Phone = class { extends = Item }
```

> [!WARNING]
> The `import` function doesn't return any value nor table. It executes all globals, so all `local`s won't be exported/imported. If you want to export something, declare it as global, and if not - as `local`.

<h3><code>Main.lua</code></h3>

```lua
import "Phone"  -- #1
import "Item"   -- #2
import "Phone"  -- #3

myNewestIPhone = Phone()
```

So, `#1` import `Phone.lua`, which imports `Item.lua`.
`#2` checks if `Item.lua` is imported. Then `#3` checks that for `Phone.lua` too. Order doesn't really matter:

```lua
-- Item.lua
Item = class { }
-- Phone.lua
Phone = class { extends = Item }
-- Main.lua
import "Phone"
import "Item"
myNewestIPhone = Phone()
```

This will work too. <br />

> [!TIP]
> As module-saving is already an optimalisation, the function still has to be invoked and check for this module. If you want max speed, try to keep import count as low as possible (don't repeat imports).

> [!CAUTION]
> If you, by accident, import current file, nothing will happen - modules are marked as imported before the import. Just don't do it in an entry file (like `Program.lua`), because it will duplicate the execution.
