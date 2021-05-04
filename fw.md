## FW

1. Access IP Config (option 2)
1. Config WAN via

2. Don't enable DHCP, your using a Static IP

2. Input proper IP for EXTERNAL Wifi, and then include the subnet mask (Use the numeral notation, for example /24)

2. Set upstream gateway to node to outside the network, Disable IPv6, and do NOT revert to HTTP


3. Don't enable VLAN, set static IP to internal network address

3. Disable IPv6

4. If done correctly, should be able to invoke a shell and ping outside the network, such as 8.8.8.8 (google) and internally, once such devices are set up.


---------------------------------------------------------------------------------------------------------------------------------------------------------
