# Phase 4 — Setting up the Windows 11 Pro client 

**Date:** 01-01-2027
**Project:** VM Playground ([VM Playground Lab Guide])
**Environment:** Desktop PC Main Drive / Windows Virtual Machine (win11)

## Goal
Build the Windows 11 virtual machine, test network functionality and set a static IP address for later stages in the project. 

## Steps
1. Build the VM in VMM: Resources - CPU - 2 cores; RAM - 4096 Mib; Storage - 60GB
2. Add a TPM module for Win 11 compatibility
3. Choose UEFI x86_64 for the firmware fro Win 11 compatibility
4. Boot into Win 11 ISO file, complete setup.
5. At the network connection page press Shift+F10 to open a terminal and input a command to reboot and allow local account creation.
6. Name the machine PC01 and create a snapshot of the clean install.
7. Check if DHCP is active and verify connectivity with ping testing (ping gateway, server ip and hostname).
8. In host, edit the dhcp range to have some IP addresses set aside for static IP. (I changed the range to 192.168.122.100 - 230). This is important to have set IP addresses that can be assigned manually to devices without conflicting with DHCP leases as is industry best practice.
9. Complete tasks in Win 11: flushdns cache and check ARP table; view resource usage (resmon); Enable Remote Desktop for future phases; create a standard user (user01); check storage health.

## Commands used
```powershell/terminal
oobe\bypassnro # Reboot and allow for local account creation
ipconfig # check DHCP IP settings
ping # verify network functionality
ipconfig /flushdns # Remove DNS cache
arp -a # view ARP table
Get-Disk # Check Storage health
```
```host terminal
sudo env EDITOR=nano virsh net-edit default # Change default editor for virsh to nano
<dhcp>
  <range start='192.168.122.100' end='192.168.122.230'/>
</dhcp> # change DHCP range
```

## Evidence
<img width="1375" height="905" alt="Phase 4 Win 11 VM overview" src="https://github.com/user-attachments/assets/1fd1c5e5-a754-47d1-9741-7da3718ffe14" />
Win 11 VM Overview
<img width="1362" height="884" alt="Phase 4 Win 11 TPM settings" src="https://github.com/user-attachments/assets/1cd08dcb-8926-4cef-93ab-392e0506b931" />
TPM settings
<img width="1243" height="383" alt="Phase 4 edit DHCP range" src="https://github.com/user-attachments/assets/b6eca4c8-c255-4028-b3b5-16b02bfe8027" />
DHCP Range edit
<img width="1218" height="691" alt="Phase 4 DHCP IP" src="https://github.com/user-attachments/assets/848c5402-84ff-44af-be67-b0bad4ea5afe" />
Win 11 DHCP settings
<img width="1205" height="706" alt="Phase 4 static IP settings" src="https://github.com/user-attachments/assets/97e76e8b-4480-4891-b1e2-73679796cbf8" />
Win 11 Static IP settings
<img width="551" height="726" alt="Phase 4 Network check + DNS" src="https://github.com/user-attachments/assets/9a035187-0559-401c-bb3a-e5276f8a6be7" />
Network check + DNS
<img width="529" height="310" alt="Phase 4 flushdns and check arp table" src="https://github.com/user-attachments/assets/fa8c92b9-2217-4e6b-97ee-a43d296abc8f" />
Flushdns and check ARP table

## Problems hit & fixes
- Upon the initial installation, there was no network device detected by Windows so I could not access the network and in the network settings menu there was no option to edit wifi or ethernet settings. This gave me some trouble but I found that Windows did not have the correct drivers for the NIC that I was using (virtio). Therefore to fix this issue I had to swap the NIC to e1000e which solved the problem immediately.
  
## What I would do differently
- This phase proceeded smoothly since I solved the DHCP issues I faced in previous phases in the initial run so I would not do anything differently. There are other things that I could do to just test system capabilities but those are unnecessary for this project.


