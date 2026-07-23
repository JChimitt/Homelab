## Network Configuration

Configured Ubuntu Server networking using Netplan.

Initial configuration:
- DHCP enabled through Hyper-V external virtual switch

Changes:
- Created external Hyper-V virtual switch
- Connected Ubuntu VM to physical LAN
- Configured static IPv4 address through Netplan
- Disabled DHCP
- Configured default gateway and DNS

Validation:
- Confirmed SSH access after network migration
- Verified routing and connectivity using:
  - ip addr
  - ip route
  - ping
  
## Troubleshooting

During configuration, SSH connectivity was temporarily lost while applying Netplan changes.

Resolution:
- Used netplan try to safely test configuration
- Verified new static IP connectivity
- Applied final configuration using netplan apply
- Reconnected successfully using the static address