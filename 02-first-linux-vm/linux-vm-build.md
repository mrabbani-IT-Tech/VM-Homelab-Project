# Phase 1 — Setting up QEMU/KVM with VMM

**Date:** 29-12-2026
**Project:** VM Playground ([VM Playground Lab Guide])
**Environment:** Desktop PC Main Drive / Linux Virtual Machine (linux01)

## Goal
Setup the linux virtual machine, install the OS, perform basic tasks and then save a snapshot of the build.

## Steps
1. In virt-manager: Create a new virtual machine and install local media (Ubuntu Server ISO).
2. Allocate resources in the setup wizard: RAM - 2048 MB; CPUs - 2 vCPU; Disk: 20 GB; Network - default NAT
3. Name the VM (linux01) and finish the install
4. Complete the following tasks to verify system functionality: Log in and update the system; Check IP address; Install a package from repo; Create a new user and switch to it; Check SSH status; ping VM from host by IP
5. Take a snapshot of the clean VM build (for backup purposes)

## Commands used
```linux01 cli
sudo apt update && sudo apt upgrade # install updates
ip - 4 a # check IPv4 
sudo apt install htop # test if installing packages from the repository works
sudo adduser labuser # create new user (labuser)
su - labuser # switch to new user
systemctl status ssh # check SSH status
```
```host terminal
ping -c 4 192.168.122.200 # ping VM from host (limited to 4 pings)
```

## Evidence
<img width="1252" height="1408" alt="Phase 3 Ubuntu Server CLI" src="https://github.com/user-attachments/assets/ba3e20cf-4563-4dd4-8d0e-3b0fcbe57500" />
## Ubuntu Server CLI
<img width="806" height="127" alt="Phase 3 IP check" src="https://github.com/user-attachments/assets/706ec5f0-8b81-408c-a060-316931f149f8" />
## IP Check
<img width="509" height="96" alt="Phase 3 Application download" src="https://github.com/user-attachments/assets/b99f19d5-afbe-4a2f-b3d4-fc2d7f5794a4" />
## Application Download
<img width="420" height="246" alt="Phase 3 New User creation" src="https://github.com/user-attachments/assets/572ac15f-dd7b-4251-bd48-e3ef4184623b" />
## New User Creation
<img width="658" height="123" alt="Phase 3 SSH check (fail)" src="https://github.com/user-attachments/assets/19cfce9e-a400-4dea-b1f4-659f834d022c" />
## SSH check (fail)
<img width="1475" height="1143" alt="Phase 3 SSH check (fix + pass)" src="https://github.com/user-attachments/assets/22dfbd10-71d4-4080-bb30-275287b0faf9" />
## SSH check (fix + pass from host terminal)
<img width="781" height="314" alt="Phase 3 Ping VM from Host" src="https://github.com/user-attachments/assets/1b2d586b-5c40-496d-b4e2-957ce156c138" />
## Ping VM from Host
<img width="544" height="508" alt="Phase 3 Snapshot Creation Wizard" src="https://github.com/user-attachments/assets/55f185dd-efaf-43d4-8f29-169335e92418" />
## Snapshot Creation Wizard
<img width="1240" height="471" alt="Phase 3 Snapshot view" src="https://github.com/user-attachments/assets/5294cf4c-f0bf-4498-aaa9-54a9a2a5ff47" />
## Snapshot Menu View

## Problems hit & fixes
- I had an issue during the VM creation in the initial phase where the VM setup wizard did not allow me to auto detect the OS on the ubuntu iso file. I found that this was because the libos / osinfo-db database did not include the OS version I was installing (26.04.1 LTS [server]). To fix this I tried to update the database but upon updating to the latest db state it still did not auto detect. I did find out however that it was inconsequential since the OS detection only was used to suggest resource allocation which I would manually adjust anyway so I just manually chose the latest Ubuntu version in this stage of the setup.
- I had an issue trying to get DHCP working during the Ubuntu Server installation. Both IPv4 and IPv6 DHCP failed. I attempted several troubleshooting steps to try and solve this issue but all failed. I got around this by setting a static IP address (192.168.122.200) which allowed me to carry on with this phase and complete all required tasks.
  
## What I would do differently
I ran into quite a lot of trouble with the DHCP failing. I spent a long time trying to get around this. If I were to change something I would have set the static IP after the first few attempts instead of attempting to fix the DHCP issue for so long. However, the troubleshooting process did provide valuable experience.

## NOTE!!!
I restarted the entire project after encountering issues with DHCP in later phases. The entire project and all related files, settings and software was deleted and I began the project from scratch. Any changes will be noted below.(30/12/2026)

- I discovered that UFW was blocking traffic from the ports being used by libvirt (dnsmasq) meaning DHCP & DNS was not able to connect to the VMs. I therefore had to allow traffic for virbr0 to pass ufw and then the linux01 vm was able to accept a dynamic IP from the DHCP server, solving the issue I had in the initial run.
- After succesfully solving the DHCP / DNS issue, I verified it with standard ping testing and then took a snapshot of the initial functioning build.

```host terminal
sudo ufw allow in on virbr0 to any port 67 proto udp    # DHCP
sudo ufw allow in on virbr0 to any port 53 proto udp    # DNS
sudo ufw allow in on virbr0 to any port 53 proto tcp
sudo ufw allow out on virbr0                            # VM traffic leaving via the bridge
sudo ufw route allow in on virbr0                       # NAT forwarding for the VMs
sudo systemctl restart libvirtd
sudo virsh net-destroy default && sudo virsh net-start default
```

<img width="1232" height="506" alt="Phase 3 repeat DHCP works" src="https://github.com/user-attachments/assets/1362db3e-c449-48f1-b2a9-67d2e3e034ab" />
DHCP working

<img width="758" height="583" alt="Testing ping linux01" src="https://github.com/user-attachments/assets/56235439-97a7-4929-87eb-5e5fd1b42e45" />
Testing connectivity and IP in linux01
