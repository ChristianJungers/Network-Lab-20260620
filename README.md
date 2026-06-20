# Insurance Campus Layer 2 Foundation Lab
![Lab-Topology]({018BE109-7BF0-498F-B103-41D492D2DC05}.png)

## Project Overview
This documentation covers the configuration, topology details, and Layer 2 design logic for a 3-story building network. This lab establishes a highly available, loop-free Layer 2 access environment utilizing Rapid-PVST+ and LACP EtherChannels, mirroring a standard enterprise deployment.

## Topology Architecture
* **Distribution Layer:** Dist-1, Dist-2
* **Access Layer:** Floor-1, Floor-2, Floor-3
* **Inter-Switch Links:**
  * Dist-1 to Dist-2: LACP Port-Channel (802.1Q Trunk)
  * Access switches are dual-homed to both Distribution switches via redundant 802.1Q Trunks.

## Spanning-Tree Protocol (STP) Design
* **Mode:** Rapid-PVST+ (spanning-tree mode rapid-pvst)
* **Primary Root Bridge:** Dist-1 (Priority 24576). Active forwarding for all VLANs.
* **Secondary Root Bridge:** Dist-2 (Priority 28672). Standby blocking, ready for failover.
* **Expected Behavior:** One uplink on each Access switch is in a Forwarding (FWD) state pointing to Dist-1, and the redundant uplink is in an Alternate/Blocking (BLK) state pointing to Dist-2.

## Verification Checklist
Ran the following commands to validate the Layer 2 environment
* show spanning-tree vlan 10 (Verify Root Bridge identity and port states)
![spanning-tree-vlan10]({5AA2F0E2-97D4-4035-9DF9-FEC9D972224F}.png)
* show etherchannel summary (Verify LACP bundle between Dist switches shows flags 'SU')
![etherchannel]({3537D5D8-48DD-4272-A9E7-0A2621D39044}.png)
* show interfaces trunk (Ensure all required VLANs are allowed and active on uplinks)
![trunk]({861D2C15-F789-49C6-9FD9-53F85E4301F7}.png)
* show mac address-table (Confirm MAC learning across the building topology)
![mac]({CCD387A8-E1C7-4310-A81D-6052CE0A2C28}.png)