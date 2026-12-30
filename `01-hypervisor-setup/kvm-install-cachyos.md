# Phase 1 — Setting up QEMU/KVM with VMM

**Date:** 25-12-2026
**Project:** VM Playground ([VM Playground Lab Guide])
**Environment:** Desktop PC Main Drive

## Goal
Install all dependencies / programs / service required for setting up the Virtual Machine Manager for this project

## Steps
1. Enable virtualisation technology (AMD-V) in Bios.
2. Verify if it is active in CachyOS desktop.
3. Install the virtualisation stack - everything needed for the Virtual Machine setup.
4. Enable libvrt service and the default NAT network.
5. Add the USER to libvrt group, log out then log in again.
6. Validate the setup so far.
7. Open VMM GUI and check if QEMU/KVM is in the connection list

## Commands used
```Terminal
2. lscpu | grep -i Virtualization
3. sudo pacman -S --needed qemu-full libvirt virt-manager virt-install dnsmasq swtpm edk2-ovmf
4. sudo systemctl enable --now libvirtd.service
   sudo virsh net-start default
   sudo virsh net-autostart default
5. sudo usermod -aG libvirt $USER
6. sudo virt-host-validate qemu
```

## Evidence
<img width="1202" height="560" alt="Phase 1 validation Pass" src="https://github.com/user-attachments/assets/2e29262e-402f-4f9d-8b2d-914bdc480fa1" />
### Step 6 Pass
<img width="1210" height="507" alt="Phase 1 validation warn" src="https://github.com/user-attachments/assets/6a34e5f2-f200-4f50-80e8-2ac04953a337" />
### Step 6 Warn
<img width="2486" height="603" alt="VMM check" src="https://github.com/user-attachments/assets/04d92e19-55a6-43b6-a4ea-2cc44c37e3ff" />
### Step 7 (Phase 1 Check)

## Problems hit & fixes
- The first time completing step 6 I received two warnings (shown in evidence section) which tripped me up for a second. I did a bit of research and found that the secure guest support feature that threw up a warning is a feature of certain server focused CPUs like AMD EPYC CPUs so it was ok to ignore this warning for this project.
- The cgroup 'devices' not available for unprivileged users occurred since modern Arch / CachyOS installs have one device controller that controls device access and only the root user can load it. That is why when running the validation command without sudo gave a warning but using the same command with sudo allowed the check to pass.
  
## Verification
- Verification was done in step 6 and 7.
## What I would do differently
This phase was very simple and the only issue came during the verification but doing some research allowed me to realise that nothing failed.
## NOTE!!!
I restarted the entire project after encountering issues with DHCP in later phases. The entire project and all related files, settings and software was deleted and I began the project from scratch. Any changes will be noted below.(30/12/2026)

- I completed all of the same verification steps as outlined above and all passed so no changes were made in the second attempt
