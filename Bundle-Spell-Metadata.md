# Summary

Spells consist of a **metadata.yaml**, a **steps** directory, and optionally a **bundle.yaml**. An example of that is https://github.com/conjure-up/spells/tree/master/openstack-novalxd

```yaml
cloud-whitelist:
- localhost
friendly-name: OpenStack with NovaLXD
options-whitelist:
  keystone:
  - admin-password
  lxd:
  - block-devices
  mysql:
  - max-connections
  neutron-gateway:
  - ext-port
  nova-compute:
  - virt-type
suggested_model_name: 'controller'
```