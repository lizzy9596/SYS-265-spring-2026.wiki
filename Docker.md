## Network Configuration
```yaml
network:
  version: 2
  ethernets:
    ens18:
      dhcp4: no
      addresses:
        - 10.0.5.12/24
      gateway4: 10.0.5.2
      nameservers:
        addresses:
          - 10.0.5.5
```
