# How to do a netboot server that autoinstalls ubuntu 22.04 ? (WIP)

## Set up a DHCP

**Do not forget to add the name of the boot file to "dhcp boot"**
**In this case we will be using `grubx64.efi`**


## Set up a different VLAN

**We used the VLAN 20 for the NETBOOT network as the server will always answer if there is a PXE request (some laptop might be configured to try to boot first on PXE)**

## Install Ubuntu server on the NETBOOT server

**Install a simple version of ubuntu server (We used ubuntu server 22.04)**

## Configure NETBOOT on the server

### Install apache2

`sudo apt update -y`

`sudo apt install apache2`

### Install TFTP

`sudo apt-get install tftpd-hpa`

**The config file at /etc/default/tftpd-hpa should look like this :**
```
# /etc/default/tftpd-hpa

TFTP_USERNAME="tftp"
TFTP_DIRECTORY="/srv/tftp"
TFTP_ADDRESS=":69"
TFTP_OPTIONS="--secure"
```

**You also need to create this directory :**

`sudo mkdir /srv/tftp`

`sudo chown -R $USER /srv/tftp`

**Then you need to :**

`sudo systemctl restart tftpd-hpa.service `

`sudo systemctl enable tftpd-hpa.service`

### Configure grub / efi

`cd /var/www/html/`

`sudo wget [https://releases.ubuntu.com/22.04.4/ubuntu-22.04.4-live-server-amd64.iso`](https://releases.ubuntu.com/22.04.4/ubuntu-22.04.4-live-server-amd64.iso)

`sudo mkdir /var/www/html/jammy/`

`sudo touch /var/www/html/jammy/user-data /var/www/html/jammy/meta-data`

`sudo nano /var/www/html/jammy/user-data`

**Then paste this :**
```
#cloud-config
autoinstall:
  # version is an Autoinstall required field.
  version: 1

  # This adds the default ubuntu-desktop packages to the system.
  # Any desired additional packages may also be listed here.
  packages:
    - ubuntu-desktop
    - python3
    - curl
    - libplist-utils
  # This adds the default snaps found on a 22.04 Ubuntu Desktop system.
  # Any desired additional snaps may also be listed here.
  snaps:
    - name: firefox
    - name: gnome-3-38-2004
    - name: gtk-common-themes
    - name: snap-store
    - name: snapd-desktop-integration

  drivers:
    install: true

  # User creation can occur in one of 3 ways:
  # 1. Create a user using this `identity` section.
  # 2. Create users as documented in cloud-init inside the user-data section,
  #    which means this single-user identity section may be removed.
  # 3. Prompt for user configuration on first boot.  Remove this identity
  #    section and see the "Installation without a default user" section.

  identity:
    realname: ''
    username: dkuadmin
    # A password hash is needed. `mkpasswd --method=SHA-512` can help.
    # mkpasswd can be found in the package 'whois'
    password: '$6$tACcQCP0s1Og8hy6$2.na8vGoDB9OzZJ7UW9Ef81CW4H/dzhbL7VT0uWgyhZez3OCs0uZV/UEqZEq.ibfJD7s5EiXOf9eB2qGVNTwJ.'
    hostname: test-ubuntu

  # Subiquity will, by default, configure a partition layout using LVM.
  # The 'direct' layout method shown here will produce a non-LVM result.
  storage:
    layout:
      name: lvm
      password: dkuadmin

  # Ubuntu Desktop uses the hwe flavor kernel by default.
  early-commands:
    - echo 'linux-generic-hwe-22.04' > /run/kernel-meta-package

  # The live-server ISO does not contain some of the required packages,
  # such as ubuntu-desktop or the hwe kernel (or most of their depdendencies).
  # The system being installed will need some sort of apt access.
  # proxy: http://192.168.0.1:3142/

  late-commands:
    # Enable the boot splash
    - >-
      curtin in-target --
      sed -i /etc/default/grub -e
      's/GRUB_CMDLINE_LINUX_DEFAULT=".*/GRUB_CMDLINE_LINUX_DEFAULT="quiet splash"/'
    - curtin in-target -- update-grub

    # Let NetworkManager handle network
    - rm /target/etc/netplan/00-installer-config*yaml
    - >-
      printf "network:\n  version: 2\n  renderer: NetworkManager"
      > /target/etc/netplan/01-network-manager-all.yaml

    # Remove default filesystem and related tools not used with the suggested
    # 'direct' storage layout.  These may yet be required if different
    # partitioning schemes are used.
    #- >-
    #  curtin in-target -- apt-get remove -y
    #  btrfs-progs cryptsetup* lvm2 xfsprogs

    # Remove other packages present by default in Ubuntu Server but not
    # normally present in Ubuntu Desktop.
    #- >-
    #  curtin in-target -- apt-get remove -y
    #  ubuntu-server ubuntu-server-minimal
    #  binutils byobu curl dmeventd finalrd gawk
    #  kpartx mdadm ncurses-term needrestart open-iscsi openssh-server
    #  sg3-utils ssh-import-id sssd thin-provisioning-tools vim tmux
    #  sosreport screen open-vm-tools motd-news-config lxd-agent-loader
    #  landscape-common htop git fonts-ubuntu-console ethtool

    # Keep cloud-init, as it performs some of the installation on first boot.
    - curtin in-target -- apt-get install -y cloud-init

    # Finally, remove things only installed as dependencies of other things
    # we have already removed.
    - curtin in-target -- apt-get autoremove -y

    # A postinstall script may optionally be used for further install
    # customization. Deploy this postinstall.sh script on the webserver.
    #- wget -O /target/etc/network/if-up.d/postinstall.sh http://10.0.0.2/postinstall.sh
    #- chmod +x /target/etc/network/if-up.d/postinstall.sh
    #- curtin in-target -- bash /postinstall.sh
    #- rm /target/postinstall.sh

  # Additional cloud-init configuration affecting the target
  # system can be supplied underneath a user-data section inside of
  # autoinstall.
  # user-data:
  #   …
```

`cd /srv/tftp/`

`sudo wget [https://releases.ubuntu.com/23.04/ubuntu-23.04-netboot-amd64.tar.gz`](https://releases.ubuntu.com/23.04/ubuntu-23.04-netboot-amd64.tar.gz)

`tar -xvf ubuntu-23.04-netboot-amd64.tar.gz  .`

`sudo nano /srv/tftp/grub/grub.cfg`

**Paste this :**

```
set timeout=30

loadfont unicode

set menu_color_normal=white/black
set menu_color_highlight=black/light-gray

menuentry "Install Dataiku Ubuntu Desktop" {
        set gfxpayload=keep
        linux   vmlinuz ip=dhcp cloud-config-url=/dev/null url=http://10.0.0.2/ubuntu-22.04.4-live-server-amd64.iso autoinstall ds="nocloud-net;s=http://10.0.0.2/jammy/" ---
        initrd  initrd
}
```

**You should be ready :)**

Source :
https://github.com/canonical/autoinstall-desktop/blob/main/README.md
https://wiki.ubuntu.com/UEFI/SecureBoot/PXE-IPv6