This is all about our homelab, and important details as we build it.
Be careful to never reveal details that would enable and external exploit.

Getting l2tp to work on a windows PC:
Create the l2tp VPN connection with the appropriate shared key, server name, user and password.
1) Disable IPv6 on the VPN connection properties that you just created.
2) In regedit, HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\PolicyAgent, create a new DWORD-32, named AssumeUDPEncapsulationContextOnSendRule, value of 1. (source: https://support.microsoft.com/en-us/help/926179/how-to-configure-an-l2tp-ipsec-server-behind-a-nat-t-device-in-windows)