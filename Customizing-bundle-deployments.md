## Purpose

Add ability to customize charm deployments

## Usage

```
$ bigdata-scaffold <project-directory>

creating project scaffold for each bundle.

<project-dir>/
   - openstack-base(bundle)
      - lxd.sh
      - nova-compute
        ./charm-config.yaml
        ./post.sh
```

### Files

Each directory will be defined by a bundle key found in `config.json` beneath that will contain each known charm as defined by an existing bundle. Beneath those charm directories will contain files to alter the state of deployment and customize the charm being deployed.

* `lxd.sh` - This is a special case where you will be deploying to a LXD controller and need to do alterations to the controllers for things like adding additional network interfaces for neutron, or loading specific kernel modules, etc. Basic checks are in place to not run the lxd script on controllers that aren't lxd, however, anything other than that is up to the user. **Note**: this will apply to all controllers.
* `charm-config.yaml` - This will feed into the final bundle as charm config options for that particular service. 
* `post.sh` - Perform post actions after the charm has been deployed. Useful for configuring things like a network bridge for Neutron to utilize.