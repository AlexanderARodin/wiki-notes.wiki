# root & sudo 
* ~# apt install sudo
* ~# sudo usermod -aG sudo Admin
* "_PermitRootLogin no_" in /etc/ssh/sshd_config
* ssh-copy-id -p Port Admin@Server

# grub
1. ~# vi /etc/default/grub
   * GRUB_TIMEOUT=1
   * GRUB_CMDLINE_LINUX_DEFAULT="nomodeset"
   * GRUB_TERMINAL=console  
   * GRUB_GFXPAYLOAD_LINUX=800X600
2. ~# update-grub


