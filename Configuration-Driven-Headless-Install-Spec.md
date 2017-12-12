Running headless installs with a YAML configuration to gain more control over your deployments.

```yaml
http_proxy: http://localhost:5252
https_proxy: http://localhost:5252

spells:
 canonical-kubernetes:
    providers:
      ec2:
        controller: "test-aws-controller"
        model: "test-aws-model"
        vpc-id: "VPC1234"
      localhost:
        controller: "test-localhost-controller"
        model: "test-localhost-model"
        lxd-network-name: "lxdbr0"
        lxd-network: "192.168.0.1/24"
        lxd-gateway: "192.168.0.1"
        lxd-network-dhcp-range-start: "192.168.0.2"
        lxd-network-dhcp-range-stop: "192.168.0.100"
        lxd-storage-pool: "my-zfs-pool"
   addons:
     helm:
       install: true
       version: "2.6.0"
   steps:
     01_select-network:
       networkplugin: "calico"
```