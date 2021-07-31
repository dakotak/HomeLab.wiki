After clone do the following:

- Change hostname
  - /etc/hostname
  - /etc/hosts
- Reset the machine id
  - rm /etc/machine-id
  - systemd-machine-id-setup
- Reboot