Each config property must be in a module.

Each module begin by `[moduleName]`

Every properties' values in this documentation are the default values, except for properties with no values, a comment should explain what is its default value

Default config file is:
~~~
[general]
height = 33
# Width is screen width if not present here
width = 
# Between 0 and 100
opacity = 40
font-size = 16

[power]
icon = 

[tray]
# Tray icons' sizes are square of `[general].height - padding` pixels
padding = 5

[volume]
icon = 
# Change volume by scrolling on it
scroll = true

[workspaces]
# Selected workspace background color
current-color = #0053a0
# Enable click to switch between workspaces
click = true

[time]
# Make the time module clickable to print seconds
click = true
~~~