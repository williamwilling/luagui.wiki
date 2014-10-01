# Creating a window

    require "gui"

    local window = gui.create_window()
    window.title = "Window Demo"

    gui.run()

# Creating a button

    require "gui"

    local window = gui.create_window()
    window.title = "Button Demo"

    local button = window:add_button()
    button.x = 10
    button.y = 10
    button.text = "OK"

    gui.run()

# Responding to a button click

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