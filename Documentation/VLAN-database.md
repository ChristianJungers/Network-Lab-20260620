# Enterprise VLAN Database

| VLAN ID | VLAN Name | Subnet Allocation | Purpose |
| :--- | :--- | :--- | :--- |
| 1 | default | N/A | Default native VLAN. Do not use for user traffic. |
| 10 | Data | 10.0.10.0/24 | Standard data network for Claims and Policy Processors. |
| 20 | Voice | 10.0.20.0/24 | Dedicated segment for VoIP Telephony. |
| 99 | Management | 10.0.99.0/24 | In-band management for IT Infrastructure access. |
| 999 | Blackhole | N/A | Parking lot for unused switch ports to enhance security. |

## Assignment Rules
* All active end-user access ports must be assigned to VLAN 10 for data and VLAN 20 for voice.
* All unused access ports must be administratively shut down and assigned to VLAN 1001.
* Switch management IP addresses must reside in VLAN 99.