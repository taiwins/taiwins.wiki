<p align="center">
<a href="#configuration">Configuration</a> &#8226;
<a href="#Documentation">Documentation</a>
</p>


# Before Installing

Note that Taiwins project is under active development and far from *perfect*. It provides just enough features to be used daily, more features are coming.

# Installing and running

Installing taiwins is straight-forward, right now the easiest way is directly get it from Archlinux [aur](https://aur.archlinux.org/packages/taiwins-git/), otherwise, compiling taiwins can be done with 3 simple steps.

```bash
git clone --recursive https://github.com/taiwins/taiwins.git && cd taiwins
meson build 
ninja -C build
```

and running taiwins using 

```bash
taiwins -s /path/to/taiwins-shell -c /path/to/taiwins-console
```


# Configuration
Taiwins is build to be extensible, configuration is done through lua at the moment, you can do quite few things right now. Including changing bindings, changing windows layout. You have the main configuration, an example of configuration is at [docs/config.lua](https://github.com/taiwins/taiwins/blob/master/docs/config.lua). 

Taiwins comes with a shell implementation and an application launcher, they have their own configs as well. By default, you can start taiwins without config to get the default experience.

## Main Configuration
taiwins will look for configuration under `${XDG_CONFIG_HOME}/taiwins/config.lua`, usually it is the `/home/username/.config/taiwins/config.lua`.

### Main Taiwins Object
```lua
taiwins = require('taiwins')
compositor = taiwins.compositor() --this get your the main compositor object
```
### Setting Input Binding.
you can bind key, pointer and touch through `compositor.bind_key()`, `compositor.bind_btn()`, `compositor:bind_axis()` and `compositor.bind_touch()`. 

They take a binding sequence (eg, "Super-x,Super-c" ) and a binding(builtin binding or a lua function) as arguments. Here is the reference of builtin bindings:
```c
TW_QUIT_BINDING,
TW_RELOAD_CONFIG_BINDING,
//QUIT taiwins, rerun configuration
//console
TW_OPEN_CONSOLE_BINDING,
//shell
TW_ZOOM_AXIS_BINDING,
TW_ALPHA_AXIS_BINDING,
//views
TW_MOVE_PRESS_BINDING,
TW_FOCUS_PRESS_BINDING,
//workspace
TW_SWITCH_WS_LEFT_BINDING,
TW_SWITCH_WS_RIGHT_BINDING,
TW_SWITCH_WS_RECENT_BINDING,
TW_TOGGLE_FLOATING_BINDING,
TW_TOGGLE_VERTICAL_BINDING,
TW_VSPLIT_WS_BINDING,
TW_HSPLIT_WS_BINDING,
TW_MERGE_BINDING,
//resize
TW_RESIZE_ON_LEFT_BINDING,
TW_RESIZE_ON_RIGHT_BINDING,
//view cycling
TW_NEXT_VIEW_BINDING,
```

### Setting keyboard layout.
You can setup the xkb rules for taiwins to use, example is below
```lua
compositor:keyboard_model('pc105')
compositor:keyboard_layout('us')
compositor:keyboard_options('ctrl:swap_lalt_lctl')
```

### Setting up the key repeat.
```lua
compositor:repeat_info(20, --repeat rate
                       400) --initial delay
```
### Setting up taiwins-shell Panel
```lua
compositor:panel_pos("top") --or "bottom"
```

### Enable xwayland
enable(disable) the xwayland through
```lua
compositor:enable_xwayland(true) -- or false
```

### Font configuration
taiwins uses fontconfig for finding the correct icon fonts on your system. While the [configuration](https://www.freedesktop.org/software/fontconfig/fontconfig-user.html) is quite complex, here is a snippet you can use, for example if we use the Nerd font "DejaVuSansMono Nerd Font":
```
<?xml version="1.0"?>                                                                                                                                                    
<!DOCTYPE fontconfig SYSTEM "/etc/fonts/fonts.dtd">                                                                                                                      
 <fontconfig>                                                                                                                                                             
        <match target="pattern">                                                                                                                                         
          <test qual="any" name="family">                                                                                                                                
           <string>icons</string>                                                                                                                                       
          </test>                                                                                                                                                        
         <edit name="family" mode="prepend">                                                                                                                            
            <string>DejaVuSansMono Nerd Font</string>                                                                                                                    
         </edit>                                                                                                                                                        
        </match>                                                                                                                                                         
</fontconfig>                                                                                                                                                            
```

### Desktop Related configuration
Taiwins is a stacking as well as a tiling window system, you can use it in either way. It has the concept of workspace, currently the limit is 8.

To get the workspaces
```lua
for _, ws in ipairs(compositor:workspaces()) do
    ws.set_layout('floating') -- or tiling as you like.
end
```
For tiling windows users, you can set the gaps between windows through
```lua
compositor.desktop_gaps(10, --inner gaps
                        10) --outer gaps
```

### Theme configuration
Taiwins has a taiwins-theme protocol, clients can use this protocol to determine the look and feel in certain way. This is quite a big topic, stay tuned.

### Output configuration
TODO

## Shell Configuration
Taiwins shell is looking for `${XDG_CONFIG_HOME}/taiwins/shell.lua`
Refer to [Shell Configuration page](https://github.com/taiwins/taiwins/wiki/Taiwins-Shell-Configuration).

### main shell object
## Console Configuration
Taiwins console is looking for `${XDG_CONFIG_HOME}/taiwins/console.lua`


# Documentation
Documentation is currently generated at build through doxygen. As we have a website [taiwins.org](https://taiwins.org), I will put the documentation there soon.
