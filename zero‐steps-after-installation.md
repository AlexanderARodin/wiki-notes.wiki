* ## root & sudo 
  * ~# apt install sudo
  * ~# sudo usermod -aG sudo \<admin>
  * "_PermitRootLogin no_" in /etc/ssh/sshd_config
  * ssh-copy-id -p \<port> \<admin>@\<server>

* ## grub
  1. ~# vi /etc/default/grub
     * GRUB_TIMEOUT=1
     * GRUB_CMDLINE_LINUX_DEFAULT="nomodeset"
     * GRUB_TERMINAL=console  
     * GRUB_GFXPAYLOAD_LINUX=800X600
  2. ~# update-grub

* ## musthave utils
  * ~# apt install -y neovim mc make git
  * ~# apt install -y tmux
  * ~# apt install -y tcpdump traceroute
* ## others
  * ~# apt install -y squashfs-tools squashfs-tools-ng
  * ~# apt install -y ntfs-3g
