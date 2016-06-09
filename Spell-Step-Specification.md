Any additional processing that needs to be done once the charms are deployed are handled through a mechanism known as **Steps**. These steps will reside in a sub-directory  **conjure/steps**.

Steps will include anything required that needs to be run before a deployment and after the deployment of charms.

There is 1 reserved filename for handling **post bootstrap**  events. That filename is **00_post-bootstrap.sh**. If you need to do any modifications to the environment or system create these scripts and place those directives there.

There is 1 reserved filename for handling verification of all applications starting before processing steps can start. That filename is **00_deploy-done.sh**.

All other steps should be created and executed in order. The naming convention suggested is to name the filenames like **step-01_clever-name.sh**, **step-02_anther-clever-name.sh**, etc.

Steps are generally shell scripts that handle any type of actions that need to be performed after the applications are ready, for example, importing Glance images and setting up Neutron networks so those users can be ready to start using OpenStack.

```
#!/bin/bash

. /usr/share/conjure-up/hooklib/common.sh

while [ $(unitStatus keystone 0) != "active" ]; do sleep 3; done
exposeResult "Keystone available" 0 "true"
```

## Step Metadata

The metadata contains information that describes the step and if there is additional input required. In order for **conjure-up** to pick up the steps metadata the filename needs to be named the same as the step with an extension of **yaml**. For example, if the step filename is **step-01-glance_import_images.sh** the metadata filename would be **step-01-glance_import_images.yaml**. The format for the metadata is as follows:

- **title:** - Single line title
- **description:** - A short description, can be multi line.
- **shortcmd:** - (optional) A short command that shows what this step does. This should normally be `juju action` provided by the charm being accessed by this step.
- **required:** - Is this step required? Typical python boolean values apply.
- **additional-input**: A list of additional inputs that can be answered during processing of each step, the keys required in each input item
  - **label** - The UI label presented to the user, should be a friendly name like, eg. First Name
  - **key** - Unique key of the input to be referenced during processing
  - **type** - Type of input. Valid inputs: text, boolean, integer
  - **default** - (optional) Default value

## Example

```yaml
title: Add user
description: Add a user
shortcmd: juju action do punt cat
additional-input:
 - "label": "Username"
   "key": "USERNAME"
   "type": "text"
   "default": "ubuntu"
 - "label": "Password"
   "key": "PASSWORD"
   "type": "password"
```