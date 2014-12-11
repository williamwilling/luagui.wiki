**Creating a label**

```lua
require "gui"

local window = gui.create_window()
window.title = "Label Demo"

local label = window:add_label()
label.x = 10
label.y = 10
label.text = "Hello, world!"

gui.run()
```

**Enabling word wrap**

```lua
require 'gui'

local window = gui.create_window()
window.title = "Word Wrap Demo"

local label = window:add_label()
label.text = "This text is too long to fit on one line, but who cares!"
label.width = 100
label.word_wrap = true

gui.run()
```