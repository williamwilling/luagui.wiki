**Creating a button**

```lua
require "gui"

local window = gui.create_window()
window.title = "Button Demo"

local button = window:add_button()
button.x = 10
button.y = 10
button.text = "OK"

gui.run()
```

**Responding to a button click**

```lua
require "gui"

local window = gui.create_window()
window.title = "Click Demo"

local button = window:add_button()
button.x = 10
button.y = 10
button.text = "OK"

function button:on_click()
  button.text = "You clicked?"
end

gui.run()
```

**Destroying a button** _v3_

```lua
require "gui"

local window = gui.create_window()
window.title = "Destroy Demo"

local button = window:add_button()
button.text = "Destroy!"

function button:on_click()
  button:destroy()
end

gui.run()
```