Any additional processing that needs to be done once the charms are deployed are handled through a mechanism known as **Steps**.

The specification aims to be self documenting and simple to process, an example step:

```
#!/bin/bash
#
# Description: Setup Identity Service

. /usr/share/conjure-up/hooklib/common.sh

keystone_status=$(unitStatus keystone 0)
while [ $keystone_status != "active" ]
do
    debug openstack "Waiting on keystone to be active"
    sleep 3
done
```

## Metadata

The metadata is defined by what's in the toplevel comment section. The following keys are supported:

- **Description:** - A short description that fits on a single line.
- **ShortCmd:** - A short command that shows what this step does. This should normally be `juju action` provided by the charm being accessed by this step.
