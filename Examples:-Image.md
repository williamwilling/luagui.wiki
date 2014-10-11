**Creating an image**

```lua
    require "gui"

    local window = gui.create_window()
    window.title = "Image Demo"

    local image = window:add_image()
    image.file = "logo.png"

    gui.run()
```

**Responding to a mouse button**

```lua
    require "gui"

    local window = gui.create_window()
    window.title = "Mouse Button Demo"

    local image = window:add_image()
    image.file = "logo.png"

    function image:on_mouse_up(button)
      if button == "left" then
        image.file = "left.jpg"
      elseif button == "right" then
        image.file = "right.jpg"
      end
    end

    gui.run()
```

**Tracking mouse movement**

```lua
    require "gui"

    local window = gui.create_window()
    window.title = "Mouse Movement Demo"
    
    local label = window:add_label()
    
    local image = window:add_image()
    image.file = "logo.png"
    image.x = 25
    image.y = label.height

    function image:on_mouse_move(x, y)
      label.text = x .. ", " .. y
    end

    gui.run()
```