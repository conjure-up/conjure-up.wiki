Configuration specification

# Options

Options are parsed from a `toml` file in the form of:

```toml
[option_name]
type = "string"
caption = "Add a option_name item"
description = "This option enables you to fly to the moon"

[option_masked]
type = "password"
caption = "Enter your password"
description = "Enter your charm password"
required = true

[option_select]
type = "select"
caption = "Choose your path"
description = "Choose the path for the service"
options = ["path a", "path b", "path c"]
```

# Types

* string - basic string input
* password - masked string input
* int - number
* bool - checkbox for boolean
* select - radio box for selection (choices)
* required - makes option required

# Additional metadata

* caption - Short item description
* description - Long summary

# Keys

The `toml` section keys in [**option_name**] will be used to identify
each section being parsed. Make those unique.
