Any additional processing that needs to be done once the charms are deployed are handled through a mechanism known as **Steps**. These steps will reside in a sub-directory  **conjure/steps**.

Steps will include anything required that needs to be run before a deployment and after the deployment of charms.

There is 1 reserved filename for handling **pre deployment**  events. That filename is **00_pre.sh**. If you need to do any modifications to the environment or system create these scripts and place those directives there.

There is 1 reserved filename for handling verification of all applications starting before processing steps can start. That filename is **00_deploy-done.sh**.

All other steps should be created and executed in order. The naming convention suggested is to name the filenames like **01_step1.sh**, **02_step2.sh**, etc.

The specification aims to be self documenting and simple to process, an example step:

```
#!/bin/bash
#
# Title: Keystone Step
# Required: 1
# Description: Setup Identity Service

. /usr/share/conjure-up/hooklib/common.sh

while [ $(unitStatus keystone 0) != "active" ]; do sleep 3; done
exposeResult "Keystone available" 0 "true"
```

## Metadata

The metadata is defined by what's in the toplevel comment section. The following keys are supported:

- **Title:** - Single line title
- **Description:** - A short description, can be multiline.
- **ShortCmd:** - A short command that shows what this step does. This should normally be `juju action` provided by the charm being accessed by this step.
- **Required:** - Is this step required? Takes 0 for No and 1 for Yes.
