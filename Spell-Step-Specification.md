For anything that needs to be done after the applications are deployed in order to have a working stack, 
we recommend breaking up this post-processing into separate individually-understandable steps to help users of your spell learn what is required to get up and going.
For example, one step in an OpenStack spell would import images into Glance, and another would set up Neutron networks.

These steps are defined via shell scripts and metadata files in a sub-directory **conjure/steps**.
The scripts must be named `step-N*` , e.g. **step-01-glance**, **step-02-keystone**, and so on. They will be executed serially in lexicographic order.


There are two reserved filenames for handling special events:

For **post bootstrap**  events, **00_post-bootstrap** is where to do any modifications to the environment or system before deploying charms.

**00_deploy-done** is a required script that is run periodically to check if the deployment is complete. This script should check juju unit status as well as higher-level status, such as internal API endpoint responsiveness.

Here's a basic example that just checks juju unit status:
```
#!/bin/bash
set -eu

. $CONJURE_UP_SPELLSDIR/sdk/common.sh

if ! juju wait -wm $JUJU_CONTROLLER:$JUJU_MODEL; then
    exposeResult "Applications did not start successfully" 1 "false"
fi

exposeResult "Applications Ready" 0 "true"
```

## Step Metadata

The metadata contains information that describes the step and if there is additional input required. In order for **conjure-up** to pick up the steps metadata the filename needs to be named the same as the step with an extension of **yaml**. For example, if the step filename is **step-01-glance_import_images.sh** the metadata filename would be **step-01-glance_import_images.yaml**. The format for the metadata is as follows:

- **title:** - Single line title
- **description:** - A short description, can be multi line.
- **shortcmd:** - (optional) A short command that shows what this step does. This should normally be `juju action` provided by the charm being accessed by this step.
- **required:** - (bool) Is this step required? Typical python boolean values apply.
- **sudo:** - (bool) Does this step require sudo support?
- **viewable:** - (bool) Is this step viewable in the UI? Must be set in order to be presented during processing step phase and for allowing users to enter input.
- **result-key:** - The key for conjure-up to access when determining the result of a step.
- **additional-input**: A list of additional inputs that can be answered during processing of each step, the keys required in each input item
  - **label** - The UI label presented to the user, should be a friendly name like, eg. First Name
  - **key** - Unique key of the input to be referenced during processing
  - **type** - Type of input. Valid inputs: text, boolean, integer, password
  - **default** - (optional) Default value

## Example

```yaml
title: Add user
description: Add a user
shortcmd: juju action do punt cat
viewable: True
result-key: add-user-result
additional-input:
 - "label": "Username"
   "key": "USERNAME"
   "type": "text"
   "default": "ubuntu"
 - "label": "Password"
   "key": "PASSWORD"
   "type": "password"
```