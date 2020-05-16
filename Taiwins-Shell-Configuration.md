## General Setup

Taiwins shell configuration provides wallpaper, context menu and creating new widgets in lua.

firstly, get the taiwins shell through:
```lua
shell = require("taiwins_shell")
```

### Setup Wallpaper

```lua
shell.set_wallpaper('path_to_your_wallpaper') -- note that this is a function, not method.
```
### widgets configuration.

You can load builtin widgets through:
```lua
shell.add_builtin_widget('clock') --"battery" is the other one.
```

Or you can config your own widget through the [nuklear lua](https://github.com/xeechou/love-nuklear/tree/nklua) gui framework. A widget has a **anchor** and a actual a **GUI window**(optional). 

The **anchor** is for displaying a clickable utf-8 label(or icons if you use icon fonts), for example, the percentage of your battery, the volume or wifi connections.

The function signature is
```lua
function sample_anchor(wiget)
    return "sample text"
end
```

**GUI window** can be used to directly interface with specific functions(eg, turn up the volume). 

The signature is 
```lua
function gui_window(ui, widget) --ui allows you to draw using nuklear functions.
    ui:layoutRow('static', 30, 80, 2)
    ui:label('hello world')
end
```
