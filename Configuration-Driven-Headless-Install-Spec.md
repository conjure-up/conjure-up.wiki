Running headless installs with a YAML configuration to gain more control over your deployments.

```yaml
controller: "test-controller"
model: "test-model"

providers:
  ec2:
    vpc-id: "VPC1234"
  localhost:
    lxd-network-name: "lxdbr0"
    lxd-network: "192.168.0.1/24"
    lxd-gateway: "192.168.0.1"
    lxd-network-dhcp-range-start: "192.168.0.2"
    lxd-network-dhcp-range-stop: "192.168.0.100"
    lxd-storage-pool: "my-zfs-pool"

spells:
 canonical-kubernetes:
   addons.helm:
     install: true
     version: "2.6.0"
   steps:
     01_select-network:
       networkplugin: "calico"
```