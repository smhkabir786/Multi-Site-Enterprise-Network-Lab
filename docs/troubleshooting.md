# Troubleshooting Log: Injected Faults

After the lab was fully built and verified, I injected faults one at a time, diagnosed each from the symptom, fixed it, and confirmed the fix. Before each fault I restored the working configuration, so every test started from a known-good state.

**Environment:** Cisco Packet Tracer 9.0.1. The addressing and device names are in the [README](../README.md).

| # | Fault | Device | Layer |
|---|---|---|---|
| 1 | Access port in the wrong VLAN | AS1 | Layer 2 |
| 2 | VLAN missing from trunk allowed list | AS1 | Layer 2 |
| 3 | Native VLAN mismatch | AS1 / DS1 | Layer 2 |
| 4 | OSPF hello-interval mismatch | HQ-R1 | Layer 3 |
| 5 | HSRP virtual IP mismatch | DS2 | Layer 3 |
| 6 | DHCP relay missing | DS1, DS2 | Layer 3 services |
| 7 | DHCP snooping trust removed | AS1 | Layer 2 security |
| 8 | Management access lockout (VTY ACL) | DS1 | Management plane |

---

## 1. Wrong access VLAN

**Fault injected (AS1):**
```
interface fa0/3
 switchport access vlan 10
```
Fa0/3 connects PC-Admin, which belongs in VLAN 99.

**What I observed:** `show vlan brief` lists `Fa0/3` under VLAN 10 (USERS) instead of VLAN 99 (MGMT). `show interfaces fa0/3 switchport` confirms it:

```
AS1#show interfaces fa0/3 switchport
Name: Fa0/3
Switchport: Enabled
Administrative Mode: static access
Operational Mode: static access
Access Mode VLAN: 10 (USERS)
```

![show vlan brief with Fa0/3 in VLAN 10](screenshots/fault1_as1_show_vlan_brief.png)


**Diagnosis:** `show vlan brief` and `show interfaces fa0/3 switchport` show which VLAN the port is in. PC-Admin's address (192.168.99.50) belongs to the management subnet, but the port places it in the Users VLAN, so it can't reach its gateway.

**Cause:** Access VLAN configured as 10 instead of 99.

**Fix:**
```
interface fa0/3
 switchport access vlan 99
```

---

## 2. VLAN missing from the trunk allowed list

**Fault injected (AS1):**
```
interface range gigabitEthernet 0/1 - 2
 switchport trunk allowed vlan 10,99
```
VLAN 20 (Servers) is no longer allowed on either uplink.

**What I observed:** PC1 could no longer reach SRV1 (192.168.20.10): all four pings timed out, 100% loss.

![PC1 ping to SRV1 fails](screenshots/fault2_pc1_ping_srv1_fails.png)


**Diagnosis:** `show interfaces trunk` lists the VLANs allowed on each trunk. With VLAN 20 missing from the allowed list, traffic for that VLAN can't cross the uplinks, so the server is cut off from everything else.

**Cause:** VLAN 20 removed from the allowed VLAN list on both AS1 uplinks.

**Fix:**
```
interface range g0/1 - 2
 switchport trunk allowed vlan 10,20,99
```

**Confirmation:** `show interfaces trunk` on AS1 shows VLANs 10, 20, and 99 allowed on both uplinks again:

![AS1 trunks carrying VLANs 10, 20 and 99](screenshots/fault2_as1_show_interfaces_trunk.png)

---

## 3. Native VLAN mismatch

**Fault injected (AS1):**
```
interface g0/1
 switchport trunk native vlan 1
```
The other end of this link (DS1 `Gi1/0/3`) uses native VLAN 999.

**What I observed:** Both switches printed a CDP warning right away:

```
AS1#
%CDP-4-NATIVE_VLAN_MISMATCH: Native VLAN mismatch discovered on GigabitEthernet0/1 (1), with DS1 GigabitEthernet1/0/3 (999).

DS1#
%CDP-4-NATIVE_VLAN_MISMATCH: Native VLAN mismatch discovered on GigabitEthernet1/0/3 (999), with AS1 GigabitEthernet0/1 (1).
```

`show interfaces trunk` shows the two ends disagreeing: AS1 `Gi0/1` reports native VLAN 1, while DS1 `Gi1/0/3` reports 999.

![AS1 trunk with native VLAN 1 on Gi0/1](screenshots/fault3_as1_trunk_native_vlan_1.png)

![DS1 trunk with native VLAN 999](screenshots/fault3_ds1_trunk_native_vlan_999.png)

**Diagnosis:** The CDP log message names both ports and both native VLAN numbers, and `show interfaces trunk` on each end confirms it. Note that in Packet Tracer, `show cdp neighbors` doesn't display the native VLAN, so it isn't useful for this fault.

**Cause:** The native VLAN is set differently on the two ends of the same trunk. Untagged frames get placed in different VLANs at each end.

**Fix:**
```
interface g0/1
 switchport trunk native vlan 999
```

**Confirmation:** Both AS1 trunks show native VLAN 999 again:

![AS1 trunks with native VLAN 999 after the fix](screenshots/fault3_as1_trunk_after_fix.png)

---

## 4. OSPF hello-interval mismatch

**Fault injected (HQ-R1):**
```
interface gigabitEthernet 0/2
 ip ospf hello-interval 5
```
DS2, on the other end of this link, still uses the default hello interval (10 seconds).

**What I observed:** After the dead timer expired, the adjacency with DS2 (3.3.3.3) dropped:

```
22:34:59: %OSPF-5-ADJCHG: Process 1, Nbr 3.3.3.3 on GigabitEthernet0/2 from FULL to DOWN, Neighbor Down: Dead timer expired
22:34:59: %OSPF-5-ADJCHG: Process 1, Nbr 3.3.3.3 on GigabitEthernet0/2 from FULL to DOWN, Neighbor Down: Interface down or detached
```

`show ip ospf neighbor` on HQ-R1 now lists only DS1 (2.2.2.2); DS2 is gone:

![HQ-R1 OSPF neighbor table without DS2](screenshots/fault4_hqr1_ospf_neighbor_missing_ds2.png)

`show ip ospf interface` shows the interface is up/up, but with a changed hello timer and no neighbors:

```
HQ-R1#show ip ospf interface gigabitEthernet 0/2
GigabitEthernet0/2 is up, line protocol is up
  Internet address is 10.0.0.5/30, Area 0
  Process ID 1, Router ID 1.1.1.1, Network Type BROADCAST, Cost: 1
  Transmit Delay is 1 sec, State DR, Priority 1
  Timer intervals configured, Hello 5, Dead 40, Wait 40, Retransmit 5
  Neighbor Count is 0, Adjacent neighbor count is 0
```


**Diagnosis:** The interface was up/up and the link worked, so this wasn't a physical problem. `show ip ospf neighbor` showed the missing neighbor, and `show ip ospf interface` revealed the non-default hello timer. OSPF neighbors must agree on the hello interval, or they discard each other's hellos.

*Note: Packet Tracer shows Dead 40 here even with Hello 5. As far as I know, real IOS would normally adjust the dead interval to 4 × hello (20 seconds) when you change the hello interval.*

**Cause:** Hello interval on HQ-R1 `Gi0/2` (5 s) did not match DS2 (10 s).

**Fix:**
```
interface gig 0/2
 no ip ospf hello-interval
```

**Confirmation:** The adjacency came back to full:
```
22:37:49: %OSPF-5-ADJCHG: Process 1, Nbr 3.3.3.3 on GigabitEthernet0/2 from LOADING to FULL, Loading Done
```

---

## 5. HSRP virtual IP mismatch

**Fault injected (DS2):**
```
interface vlan 10
 standby 10 ip 192.168.10.254
```
The correct virtual IP for group 10 is 192.168.10.1.

**What I observed:** DS2 immediately logged a mismatch:

```
%HSRP-4-DIFFVIP1: Vlan10 Grp 10 active routers virtual IP address 192.168.10.1 is different to the locally configured address 192.168.10.254
```

`show standby brief` on DS2 shows group 10 with the wrong virtual IP, while DS2 remains Standby and DS1 (192.168.10.2) remains the active router:

```
DS2#show standby brief
                     P indicates configured to preempt.
                     |
Interface   Grp  Pri P State    Active          Standby         Virtual IP
Vl10        10   100 P Standby  192.168.10.2    local           192.168.10.254
Vl20        20   110 P Active   local           192.168.20.2    192.168.20.1
Vl99        99   100 P Standby  192.168.99.2    local           192.168.99.1
```

**Diagnosis:** The log message names both virtual IPs, the one the active router uses (192.168.10.1) and the one configured locally (192.168.10.254). `show standby brief` confirms it: DS2's group 10 line shows 192.168.10.254, while its other groups use .1 addresses. Because the two routers disagree on the virtual IP, DS2 would likely not take over cleanly if DS1 failed.

**Cause:** Wrong virtual IP configured under VLAN 10 on DS2.

**Fix:**
```
interface vlan 10
 standby 10 ip 192.168.10.1
```

---

## 6. DHCP relay missing

**Fault injected (DS1 and DS2):**
```
interface vlan 10
 no ip helper-address 192.168.20.10
```
The DHCP server (SRV1) is in VLAN 20, so the VLAN 10 gateways forward DHCP requests to it with this command.

**What I observed:** PC1 asked for a new address and failed. Its IP Configuration window reports "DHCP failed. APIPA is being used", and `ipconfig` shows a 169.254.x.x link-local address, a 255.255.0.0 mask, and no default gateway.

![PC1 IP Configuration showing DHCP failed](screenshots/fault6_pc1_dhcp_failed_apipa.png)

![PC1 ipconfig with a 169.254 address](screenshots/fault6_pc1_ipconfig_169_address.png)

On both distribution switches, the VLAN 10 interface is missing the `ip helper-address` line (it still has its address and HSRP configuration):

![DS1 Vlan10 configuration without a helper address](screenshots/fault6_ds1_vlan10_no_helper_address.png)

![DS2 Vlan10 configuration without a helper address](screenshots/fault6_ds2_vlan10_no_helper_address.png)

**Diagnosis:** An address in the 169.254.0.0/16 range means the host sent DHCP requests and got no reply. A DHCP request is a broadcast and doesn't cross VLAN boundaries, so a server in another VLAN needs a relay on the gateway. `show running-config | section interface Vlan10` on the gateways showed no helper address.

**Cause:** `ip helper-address` removed from the VLAN 10 interfaces on both DS switches.

**Fix:**
```
interface vlan 10
 ip helper-address 192.168.20.10
```
Applied on both DS1 and DS2.

---

## 7. DHCP snooping trust removed

**Fault injected (AS1):**
```
interface range gigabitEthernet 0/1 - 2
 no ip dhcp snooping trust
```
The relay was correct at this point. Only the snooping trust on the uplinks changed.

**What I observed:** `show ip dhcp snooping` lists `GigabitEthernet0/1` and `GigabitEthernet0/2` as untrusted (`Trusted: no`), alongside the access port `FastEthernet0/1`:

![AS1 DHCP snooping with untrusted uplinks](screenshots/fault7_as1_snooping_uplinks_untrusted.png)


**Diagnosis:** With DHCP snooping on, the switch drops DHCP server replies (offers and acknowledgements) received on untrusted ports. The replies from SRV1 reach AS1 over the uplinks from the DS switches, so those ports must be trusted. `show ip dhcp snooping` shows which ports are trusted.

**Cause:** The trusted state was removed from both uplinks.

**Fix:**
```
interface range gigabitEthernet 0/1 - 2
 ip dhcp snooping trust
```

---

## 8. Management access lockout (VTY ACL)

**Fault injected (DS1):**
```
ip access-list standard VTY-ADMIN
 no permit 192.168.99.0 0.0.0.255
 permit 192.168.50.0 0.0.0.255
```
The VTY lines on DS1 use this ACL, and 192.168.50.0/24 doesn't exist in the lab.

**What I observed:** The ACL on DS1 permits only 192.168.50.0/24:

![DS1 ACL permitting only 192.168.50.0](screenshots/fault8_ds1_acl_permits_only_192-168-50.png)

From PC-Admin, DS1 still answered pings (4 of 4), but SSH was refused with no password prompt:

![PC-Admin ping works, SSH refused](screenshots/fault8_pcadmin_ping_ok_ssh_refused.png)

SSH from the same PC to DS2 and AS1 still worked, so the problem was specific to DS1:

![PC-Admin SSH to DS2 works](screenshots/fault8_pcadmin_ssh_ds2_ok.png)

![PC-Admin SSH to AS1 works](screenshots/fault8_pcadmin_ssh_as1_ok.png)

**Diagnosis:**
1. The device answers pings, so the network path, VLANs, and routing are fine.
2. "Connection refused" (not a password prompt, not a timeout) means the device was reached and rejected the session itself.
3. DS2 and AS1 accept SSH from the same PC, so the problem is local to DS1.
4. From the console (the CLI tab, which doesn't depend on SSH), `show ip ssh` showed SSH enabled (version 2.0), `show running-config | include access-class` showed `access-class VTY-ADMIN in`, and `show access-lists VTY-ADMIN` showed it permitting only 192.168.50.0/24, so PC-Admin (192.168.99.50) was blocked.

![DS1 console diagnosis](screenshots/fault8_ds1_console_diagnosis.png)

**Cause:** The VTY access list on DS1 no longer included the management subnet.

**Fix:**
```
ip access-list standard VTY-ADMIN
 no permit 192.168.50.0 0.0.0.255
 permit 192.168.99.0 0.0.0.255
```

**Confirmation:** The ACL again permits 192.168.99.0/24, and SSH from PC-Admin to DS1 works:

![DS1 ACL after the fix](screenshots/fault8_ds1_acl_after_fix.png)

![PC-Admin SSH to DS1 works after the fix](screenshots/fault8_pcadmin_ssh_ds1_ok_after_fix.png)

---

## Summary of troubleshooting approach

1. Confirm the symptom from the end host (ping, `ipconfig`).
2. Check the link and interface state (`show interfaces trunk`, `show vlan brief`, `show ip ospf interface`).
3. Compare both ends of the link for matching settings (VLANs, native VLAN, timers, virtual IP).
4. Read the log messages: CDP, OSPF, and HSRP all name the mismatch.
   Compare the failing device with a similar one that works (for example DS1 with DS2 and AS1 in fault 8) to narrow down the cause.
5. Fix one thing at a time and confirm with the same command that showed the problem.
