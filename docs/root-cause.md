# Root-Cause Assessment

The most defensible final description of Johan is a **persistent Windows configuration/networking corruption state** rather than a single bad executable or confirmed malware specimen.

A preserved malformed Winsock catalog state was one verified defect. Repairing persistent SYSTEM state was followed by the first normal installed-OS boot. After boot, the machine still exhibited a second, live Winsock failure: catalog enumeration succeeded but explicit IPv4 TCP socket creation returned WSAEINVAL / 10022. This error propagated into the WinHTTP → Windows Connection Manager → Wireless AutoConfig dependency chain.

A supported Winsock reset removed the remaining live failure and restored WLAN functionality.

The exact historical operation that originally produced the persistent damaged state is not proven. A network-reset sequence is temporally associated with the incident, but publication should not state that it definitively caused the failure.
