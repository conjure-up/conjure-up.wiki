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
additional-input:
 - "label": "Username"
   "key": "USERNAME"
   "type": "text"
   "default": "ubuntu"
 - "label": "Password"
   "key": "PASSWORD"
   "type": "password"
```

## Storing step results

Each step is connected to a redis backend that is organized by the following step pattern: `conjure-up.$CONJURE_UP_SPELL.$CONJURE_UP_STEP.result`

For example, if you deployed `conjure-up kubernetes-core` and on the step to download **kubectl** which is in step file **step-01_get-kubectl** then in order to store the result of that step you would run:

```
redis-cli set "conjure-up.$CONJURE_UP_SPELL.$CONJURE_UP_STEP.result" "Location of kubectl is ~/bin/kubectl"
```

**conjure-up** will already know how to retrieve this and process that result.

### Communicating with other steps

Communicating can be handled in any way the author sees fits, however, we do recommend the following pattern:

***conjure-up.$CONJURE_UP_SPELL.step-result-key**

This is to allow namespacing of your keys you wish to retrieve from redis in other steps.

```
redis-cli get "conjure-up.kubernetes-core.kubectl_location_path"
```

Spell authors will already know what those step filenames are and what they do so it's just a matter of hardcoding in those values when retrieving results from the redis backend.