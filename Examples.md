**Creating a window**

    require "gui"

    local window = gui.create_window()
    window.title = "Window Demo"

    gui.run()

** Creating a label **

    require "gui"

    local window = gui.create_window()
    window.title = "Label Demo"

    local label = window:add_label()
    label.x = 10
    label.y = 10
    label.text = "Hello, world!"

    gui.run()

**Creating a button**

    require "gui"

    local window = gui.create_window()
    window.title = "Button Demo"

    local button = window:add_button()
    button.x = 10
    button.y = 10
    button.text = "OK"

    gui.run()

**Responding to a button click**

    require "gui"

    local window = gui.create_window()
    window.title = "ClickDemo"

    local button = window:add_button()
    button.x = 10
    button.y = 10
    button.text = "OK"

    function button:on_click()
      button.text = "You clicked?"
    end

    gui.run()