This page documents the general guidelines on how UI elements in conjure-up should respond to particular keys when entered.

* `q` or `Q`: If not in a text entry field, these will quit conjure-up.
* `R`: If not in a text entry field, refresh the display (mostly for debugging).
* `meta s` (a.k.a. `alt s`): Switch between the button bar and the main window input area.
* `tab`: This should switch to the next field.  If there are no more fields, it will change focus to the button bar at the bottom of the screen.
* `shift tab`: This should switch to the previous field.  If on the first field, it should move to the button bar at the bottom.  If on the button bar, it should move to the last field.
* `down arrow`: This should move to the next line of a multi-line field, or the next field of a multi-field form.  If there are no more lines or fields, it should do nothing.
* `up arrow`: This should move to the previous line of a multi-line field, or the previous field of a multi-field form.  If there are no more lines or fields, it should do nothing.
* `page down`: This should move to the next field of a multi-field form, regardless of how many lines that field has.  If there are no more fields, it should do nothing.
* `page up`: This should move to the previous field of a multi-field form, regardless of how many line that field has.  If there are no more fields, it should do nothing.
* `enter`: This should submit the current field and move to the next one, or submit the current form if there are no more input fields.