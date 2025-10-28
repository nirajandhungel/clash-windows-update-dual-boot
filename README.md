# Fix GRUB Rescue After Windows Update (Dual Boot Issue)

Sometimes, after a **Windows update**, the **GRUB bootloader** (used by Linux in dual-boot setups) can get overwritten or corrupted — leading to the `grub rescue>` prompt.

This guide helps you recover your Linux bootloader manually.

---

## 1. Enter GRUB Rescue

When you see:
grub rescue>


Run the following command to list available disks and partitions:
    grub rescue>ls
Example output:

    (hd0) (hd0,gpt1) (hd0,gpt2) (hd1,gpt5) (hd1,gpt6)



## 2. Find Your Linux Partition


Try each partition using ls until you find one showing 'Filesystem is ext2' (this indicates your Linux filesystem):

Bash

    grub rescue>ls (hd1,gpt6)

Once you find it, set it as the root and prefix:

Bash

    set root=(hd1,gpt6)
    set prefix=(hd1,gpt6)/boot/grub
    insmod normal
    normal

This should boot you into your Linux system.

## 3. Reinstall GRUB from Linux
Once booted, open a terminal and run:

Bash

    sudo grub-install /dev/nvme0n1
    sudo update-grub
    
⚠️ Important: Replace /dev/nvme0n1 with your main drive (e.g., /dev/sda or /dev/vda), not a partition like /dev/nvme0n1p1.