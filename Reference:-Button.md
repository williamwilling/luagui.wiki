#Button
A button in a window or on a dialog box.

##Members

properties | description
-----------|------------
anchor | The sides of the window the button anchors to.
background_color | The button's background color.
height | The button's height in pixels.
text | The text that is displayed on the button.
text_color | The color of the text on the button.
width | The button's width in pixels.
x | The x-coordinate of the button.
y | The y-coordinate of the button.

functions | description
----------|------------
click() | Simulates a mouse click on the button.

events | description
-------|------------
on_click() | Occurs when the user clicks the button with the left mouse button.
on_mouse_down(button, x, y) | Occurs when he user releases a mouse button while the mouse cursor is over the button.
on_mouse_move(x, y) | Occurs when the user moves the mouse cursor over the button.
on_mouse_up(button, x, y) | Occurs when the user presses a mouse button while the mouse cursor is over the button.