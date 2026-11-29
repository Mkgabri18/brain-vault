---
title: "QEMU / KVM — Configurazione Servizi, Permessi e Rete"
aliases: ["QEMU Status & Use", "libvirtd KVM"]
tags: ["devops", "documentation"]
area: "resources"
status: "consolidated"
created: 2026-11-29
updated: 2026-11-29
---

## Services
```bash
sudo systemctl enable libvirtd.service
sudo systemctl start libvirtd.service

# Check that the service is running (press 'q' to quit):

systemctl status libvirtd.service
```
## Enable low level user to use KVM
Edit with your favorite editor **libvirt.conf** -   `sudo nano /etc/libvirt/libvirtd.conf`

Uncomment rows
```bash
unix_sock_group = "libvirt"
unix_sock_rw_perms = "0770"
```

Add your user to the  `libvirt`  group
```
sudo usermod -G libvirt -a `whoami`
newgrp libvirt
```
Restart libvirt service
```bash
sudo systemctl restart libvirtd.service
```

## Enabled NAT Network
Show network list and status
```bash
sudo virsh net-list default
```
Start for default
```bash
sudo virsh net-start default
```

## Autorstart

```bash
sudo virsh net-autostart default
```

## Note Correlate

- [[Terminal/Qemu/Installation|QEMU Installation]] — Pacchetti richiesti per QEMU/KVM su Manjaro