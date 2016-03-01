## Purpose

Add ability to customize charm deployments

## Usage

```
$ bigdata-scaffold <project-directory>

creating project scaffold for each bundle.

<project-dir>/
   - openstack-base(bundle)
      - nova-compute
        ./charm-options.yaml
        ./pre.sh
        ./post.sh
```

### Files

Each directory will be defined by a bundle key found in `config.json` beneath that will contain each known charm as defined by an existing bundle. Beneath those charm directories will contain files to alter the state of deployment and customize the charm being deployed.

* `charm-options.yaml` - This will feed into the final bundle as charm config options for that particular service. 
* `pre.sh` - Perform actions on the machine/service prior to actually deploying the service. For example, adding additional network interfaces to a container while in the LXD controller.
* `post.sh` - Perform post actions after the charm has been deployed. Useful for configuring things like a network bridge for Neutron to utilize.