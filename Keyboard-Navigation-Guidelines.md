This page documents the general guidelines on how UI elements in conjure-up should respond to particular keys when entered.

* `q` or `Q`: If not in a text entry field, these will quit conjure-up.
* `R`: If not in a text entry field, refresh the display (mostly for debugging).
* `tab`: This should switch between the main input area and the button bar at the bottom, and back again.
* `shift tab`: This should be the same as `tab`.
* `down arrow`: This should move to the next line of a multi-line field, or the next field of a multi-field form.  If there are no more lines or fields, it should do nothing.
* `up arrow`: This should move to the previous line of a multi-line field, or the previous field of a multi-field form.  If there are no more lines or fields, it should do nothing.
* `page down`: This should move to the next field of a multi-field form, regardless of how many lines that field has.  If there are no more fields, it should do nothing.
* `page up`: This should move to the previous field of a multi-field form, regardless of how many line that field has.  If there are no more fields, it should do nothing.
* `enter`: This should submit the current field and move to the next one, or submit the current form if there are no more input fields.  If the currently selected value of the current field is not activated (e.g., in a list of radio group choices), it should be selected before the field or form is submitted.  If the current field is a checkbox that is not activated, it should remain unactivated and the field or form should be submitted.