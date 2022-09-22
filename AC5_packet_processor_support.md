AC5 Packet Processor is supported under the following limitations:

No NAT support
No anti-polarization hash
VLAN limit - 4K Vlans pool is used both for kernel vids and internal (ports, 802.1D bridges, VRFs).
Kernel cannot use internal vids. These are allocated 2K going upwards.
No DSCP to TC mapping.
AC5 CNC does not have a drop pass client, hence drop by CPU code is not supported
SCT limited to 31 rules
No ePCL UDBs. Only two types of 16 bytes iPCL UDB. This limits the complexity of rules supported for AC5.
Complex rules supported for AC3X/AC5X will not be supported for AC5.

ACL specific L2 limitations : layer 2 / VLAN rules only work with templates
