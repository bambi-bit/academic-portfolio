# Server Virtualization

Ran VMware ESXi 6.7 as a virtual machine inside VMware Workstation (nested virtualization), then created an Ubuntu Server VM on it.

| Machine | Configuration |
|---|---|
| ESXi host VM | 4 GB RAM, 2 processors, 40 GB disk, NAT |
| Ubuntu guest | Ubuntu Server 24.04.5, 2 GB RAM, 20 GB disk |

## Steps
1. Created the ESXi VM in VMware Workstation.
2. Checked virtualization support on the Windows host with `systeminfo`.
3. Installed ESXi and opened the web client at its IP (192.168.121.129).
4. Uploaded the Ubuntu ISO to the datastore.
5. Created and installed the Ubuntu Server VM.

## Screenshots

### esxi vm specs
![01-esxi-vm-specs](screenshots/01-esxi-vm-specs.png)

### systeminfo
![02-systeminfo](screenshots/02-systeminfo.png)

### esxi installing
![03-esxi-installing](screenshots/03-esxi-installing.png)

### esxi console ip
![04-esxi-console-ip](screenshots/04-esxi-console-ip.png)

### iso upload
![05-iso-upload](screenshots/05-iso-upload.png)

### ubuntu vm created
![06-ubuntu-vm-created](screenshots/06-ubuntu-vm-created.png)

### ubuntu booted
![07-ubuntu-booted](screenshots/07-ubuntu-booted.png)
