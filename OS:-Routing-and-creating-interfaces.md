### Create tap device

ip tuntap add name tap0 mode tap

### Assign ip to bring it up

ifconfig tap0 192.168.2.2/24

### adding a route using a gateway on the new tap device

ip route add 192.168.10.0/24 via 192.168.2.1 dev tap0