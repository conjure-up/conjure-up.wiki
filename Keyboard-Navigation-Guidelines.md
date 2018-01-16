This page documents the general guidelines on how UI elements in conjure-up should respond to particular keys when entered.

* `q` or `Q`: If not in a text entry field, these will quit conjure-up.
* `tab`: This will switch to the next field.  If there are no more fields, it will change focus to the button bar at the bottom of the screen.
* `shift tab`: This will switch to the previous field.  If on the first field, it will move to the button bar at the bottom.  If on the button bar, it will move to the last field.
* `down arrow`: This will move to the next line of a multi-line field, or the next field of a multi-field form.  Otherwise, it will scroll the screen if there is more content than will fit.
* `up arrow`: This will move to the previous line of a multi-line field, or the previous field of a multi-field form.  Otherwise, it will scroll the screen if there is more content than will fit.
* `page down`: This will scroll by 10 lines.
* `page up`: This will scroll by 10 lines.
* `enter`: This will submit the current field and move to the next one, or submit the current form if there are no more input fields.
* `meta/alt b`: Go to the previous screen, if any.
* `meta/alt s`: Switch between the button bar and the main window input area.
* `h` or `?`: Show the help screen with this information.