# Arch Linux Installation

<br>

## Step 1. Set Keyboard Layout (Optional)
```bash
ls /usr/share/kbd/keymaps/**/us*.map.gz
loadkeys us
echo KEYMAP=us > /etc/vconsole.conf
```

<br>

---

<br>

## Step 2. Verify Boot Mode
> If the directory exists and doesn't error, you are in UEFI mode. If it doesn't exist, you are using BIOS mode and please keep attention of the following steps which there are some perts will be specified for BIOS mode (so there are some changes).
```bash
ls /sys/firmware/efi/efivars 
```

<br>

---

<br>

## Step 3. Test Internet Connection & Set System Clock
```bash
timedatectl set-ntp true
timedatectl status

ping -c 4 google.com
```

<br>

---

<br>

## Step 4. Network configuration
* IWCTL
```bash
iwctl
device list # Find your wireless device name
station wlan0 scan #scan for networks (replace wlan0 with your actual device name)
station wlan0 get-networks #list available networks
station wlan0 connect MyWiFiName # Connect to your Wi-Fi (replace MyWiFiName with your actual network SSID)

exit
```
*  If you are plugged into Ethernet
```bash
systemctl restart systemd-networkd
```

<br>

---

<br>

## Step 5. Format the disk and create partitions
* For UEFI mode
```bash
# Partition the disk
cfdisk /dev/nvme0n1

# Inside cfdisk create:
# 1. nvme0n1p1: 1 GB EFI System partition (Type: EFI System)
# 2. nvme0n1p2: 16 GB Linux Swap partition (Type: Linux swap)
# 3. nvme0n1p3: Remaining space for Linux Root (Type: Linux root x86-64)

# Format partitions
mkfs.fat -F32 /dev/nvme0n1p1
mkswap /dev/nvme0n1p2
mkfs.btrfs -f /dev/nvme0n1p3

# Mount the root partition temporarily to create subvolumes
mount /dev/nvme0n1p3 /mnt
btrfs subvolume create /mnt/@
btrfs subvolume create /mnt/@home
btrfs subvolume create /mnt/@cache
btrfs subvolume create /mnt/@log
umount /mnt

# Mount subvolumes with optimized Btrfs mount options
mount -o noatime,compress=zstd,subvol=@ /dev/nvme0n1p3 /mnt
mkdir -p /mnt/{boot/efi,home,var/cache,var/log}

mount -o noatime,compress=zstd,subvol=@home /dev/nvme0n1p3 /mnt/home
mount -o noatime,compress=zstd,subvol=@cache /dev/nvme0n1p3 /mnt/var/cache
mount -o noatime,compress=zstd,subvol=@log /dev/nvme0n1p3 /mnt/var/log

# Mount EFI to /mnt/boot/efi
mount /dev/nvme0n1p1 /mnt/boot/efi

# Enable swap
swapon /dev/nvme0n1p2
```
<br>

* For BIOS mode
```bash
# Partition the disk with cfdisk
cfdisk /dev/nvme0n1

# Create the following layout:
# nvme0n1p1: 1 GB partition (Type: BIOS boot) — Leave this unformatted; GRUB uses raw space here.
# nvme0n1p2: 16 GB Linux Swap partition (Type: Linux swap)
# nvme0n1p3: Remaining space (Type: Linux root x86-64)

# Format swap and root (do NOT format nvme0n1p1)
mkswap /dev/nvme0n1p2
mkfs.btrfs -f /dev/nvme0n1p3

# Mount root partition temporarily to create subvolumes
mount /dev/nvme0n1p3 /mnt
btrfs subvolume create /mnt/@
btrfs subvolume create /mnt/@home
btrfs subvolume create /mnt/@cache
btrfs subvolume create /mnt/@log
umount /mnt

# Mount subvolumes with Btrfs options
mount -o noatime,compress=zstd,subvol=@ /dev/nvme0n1p3 /mnt
mkdir -p /mnt/{home,var/cache,var/log} # Note: boot/efi is NOT needed for BIOS

mount -o noatime,compress=zstd,subvol=@home /dev/nvme0n1p3 /mnt/home
mount -o noatime,compress=zstd,subvol=@cache /dev/nvme0n1p3 /mnt/var/cache
mount -o noatime,compress=zstd,subvol=@log /dev/nvme0n1p3 /mnt/var/log

# Enable Swap
swapon /dev/nvme0n1p2
```

<br>

### Btrfs structure
```text
Btrfs System Layout
├── @           ---> /               (Root System)
├── @home       ---> /home           (User Data)
├── @cache      ---> /var/cache      (Package/App Caches)
├── @log        ---> /var/log        (System Logs)
└── @snapshots  ---> /.snapshots     (Snapper Restore Points)
```

<br>

---

<br>

## Step 6. Install base System 
```bash
pacstrap -K /mnt base linux linux-firmware nano btrfs-progs

# Generate filesystem table
genfstab -U /mnt >> /mnt/etc/fstab
```

<br>

---

<br>

## Step 7. Enter the Chroot Environment 
* For UEFI mode
```bash
arch-chroot /mnt

# Hostname
echo my-arch-laptop > /etc/hostname

# --- FIXED LOCALE SETUP (Automated sed to eliminate typos) ---
sed -i 's/#en_US.UTF-8 UTF-8/en_US.UTF-8 UTF-8/' /etc/locale.gen
locale-gen
echo "LANG=en_US.UTF-8" > /etc/locale.conf
export LANG=en_US.UTF-8
export LC_ALL=C.UTF-8

# CPU Microcode
pacman -S --noconfirm intel-ucode # Or amd-ucode for AMD CPUs

# Install GRUB
pacman -S --noconfirm grub efibootmgr os-prober
grub-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=GRUB --removable --disable-shim-lock
grub-mkconfig -o /boot/grub/grub.cfg
```

<br>

* For BIOS mode
```bash
arch-chroot /mnt

# Hostname
echo my-arch-laptop > /etc/hostname

# --- FIXED LOCALE SETUP (Automated sed to eliminate typos) ---
sed -i 's/#en_US.UTF-8 UTF-8/en_US.UTF-8 UTF-8/' /etc/locale.gen
locale-gen
echo "LANG=en_US.UTF-8" > /etc/locale.conf
export LANG=en_US.UTF-8
export LC_ALL=C.UTF-8

# CPU Microcode
pacman -S --noconfirm intel-ucode # Or amd-ucode for AMD CPUs

# Install GRUB to MBR / BIOS drive (Target whole disk, NOT partition)
pacman -S --noconfirm grub os-prober
grub-install --target=i386-pc /dev/nvme0n1
grub-mkconfig -o /boot/grub/grub.cfg
```

<br>

---

<br>

## Step 8. User Management
```bash
# 1. Install Sudo
pacman -S --noconfirm sudo

# 2. Create personal user and add to wheel group
useradd -m -G wheel my_username

# 3. Set user password
passwd my_username

# 4. Configure sudoers with strict read-only permissions (0440)
echo "%wheel ALL=(ALL:ALL) ALL" > /etc/sudoers.d/wheel
chmod 0440 /etc/sudoers.d/wheel
```

<br>

---

<br>

## Configure Swappiness (Optional)
- This is important for reducing the usage of your storage device
- Linux kernel usually set the swappiness to 60 which will prioritize the usage of storage device other than our RAM
```bash
# Check the current swappiness value
cat /proc/sys/vm/swappiness

# Edit `/etc/sysctl.conf` to change the value permanently
# Press Ctrl + o and Ctrl + x to save the configured file
vm.swappiness = 10

# Run this following command line to apply changes
su # Enter root environment
sysctl -p
```

<br>

---

<br>

## Step 9. Clean up and First boot
```bash
exit
umount -R /mnt
reboot
```

<br>

---

<br>

## Step 10. GPU Drivers Installation
* You may install the GPU Driver by following the GPU you use so you don't need to install intel GPU if you are using AMD GPU
```bash
sudo pacman -S nvidia-utils nvidia-settings nvidia-open-dkms linux-headers libva-nvidia-driver libva-utils # nvidia drivers

sudo pacman -S linux-firmware mesa vulkan-intel intel-media-driver libva-utils intel-gpu-tools # intel drivers

sudo pacman -S mesa lib32-mesa xf86-video-amdgpu vulkan-radeon lib32-vulkan-radeon # AMD GPU
```

<br>

---

<br>

## NVIDIA GPU Configuration
> These configurations assume you're using the proprietary NVIDIA kernel modules and GRUB. Ensure the NVIDIA modules are compatible with your installed kernel and driver package.

### 1. Configure NVIDIA Kernel Modules
- Add the following line to `/etc/mkinitcpio.conf`
> **Explanation:** Ensures that the essential NVIDIA kernel modules are loaded early during the boot process. This helps initialize the NVIDIA GPU and its display components before the graphical environment starts.
```text
MODULES=(nvidia nvidia_modeset nvidia_uvm nvidia_drm)
```

<br>

### 2. Configure GRUB Kernel Parameters
> **Explanation:** Configures the `kernel boot parameters` to optimize `NVIDIA GPU initialization` and `system security`.
```text
GRUB_CMDLINE_LINUX_DEFAULT="loglevel=3 quiet rhgb rd.driver.blacklist=nouveau,nova_core modprobe.blacklist=nouveau,nova_core nvidia-drm.modeset=1 nvidia-drm.fbdev=1 acpi_backlight=native lsm=landlock,lockdown,bpf"
```

<br>

### 3. Apply the Configuration Changes
- After modifying both files, **regenerate** the `initramfs` and **update** `GRUB`
```bash
sudo mkinitcpio -P
sudo grub-mkconfig -o /boot/grub/grub.cfg
```

| Option                                    | Purpose                                                                          |
| ----------------------------------------- | -------------------------------------------------------------------------------- |
| `loglevel=3 quiet rhgb`                   | Reduces boot messages and provides a cleaner startup experience.                 |
| `rd.driver.blacklist=nouveau,nova_core`   | Prevents Nouveau and Nova Core drivers from loading during the initramfs stage.  |
| `modprobe.blacklist=nouveau,nova_core`    | Prevents Nouveau and Nova Core drivers from being loaded through `modprobe`.     |
| `nvidia-drm.modeset=1`                    | Enables NVIDIA DRM Kernel Mode Setting (KMS) for improved Wayland compatibility. |
| `nvidia-drm.fbdev=1`                      | Enables NVIDIA DRM framebuffer device support.                                   |
| `acpi_backlight=native`                   | Uses native ACPI backlight control for laptop screen brightness.                 |
| `apparmor=1`                              | Enables the AppArmor security module.                                            |
| `lsm=landlock,lockdown,yama,bpf`          | Specifies the order in which Linux Security Modules (LSMs) are initialized.      |

<br>

---

<br>

## Step 11. Configure Audio and Bluetooth
```bash
# Install Firmware and Audio Stack Packages
sudo pacman -S --needed pipewire wireplumber pipewire-alsa pipewire-pulse pipewire-jack alsa-utils sof-firmware alsa-firmware

# Load the Intel SOF Kernel Module
sudo modprobe snd_sof_pci_intel_tgl

# Enable and Start Pipewire User Service
systemctl --user enable --now pipewire.socket pipewire-pulse.socket pipewire.service pipewire-pulse.service wireplumber.service



# Install Bluetooth Packages
pacman -S bluez bluez-utils

systemctl enable --now bluetooth.service

reboot
```

<br>

---

<br>

## Step 12. Firewalld
```bash
# Install firewalld and the graphical configuration too
sudo pacman -S --noconfirm firewalld firewall-config

# Enable and start the service
sudo systemctl enable --now firewalld

sudo nano /etc/default/grub
GRUB_CMDLINE_LINUX_DEFAULT="loglevel=3 quiet rhgb rd.driver.blacklist=nouveau,nova_core modprobe.blacklist=nouveau,nova_core nvidia-drm.modeset=1 nvidia-drm.fbdev=1 acpi_backlight=native lsm=landlock,lockdown,yama,bpf"
# Ctrl + O, Enter, then Ctrl + X

sudo grub-mkconfig -o /boot/grub/grub.cfg



# Automatically inject nvidia modules into mkinitcpio.conf for early loading (KMS)
sudo sed -i 's/^MODULES=(\s*/MODULES=(nvidia nvidia_modeset nvidia_uvm nvidia_drm /; s/ )/)/' /etc/mkinitcpio.conf

# Regenerate the initramfs
sudo mkinitcpio -P

# Regenerate grub one more time to apply the command line arguments
sudo grub-mkconfig -o /boot/grub/grub.cfg
```

<br>

---

<br>

## Harden your system security
- Tweak these following kernel parameters that can improve security.
```bash
sudo nano /etc/sysctl.d/99-security.conf
```

- Paste this following lines into the `99-security.conf` file
```bash
# Prevent kernel pointer leaks
kernel.kptr_restrict = 2

# Restrict access to kernel logs
kernel.dmesg_restrict = 1

# Restrict kernel debugging through ptrace
kernel.yama.ptrace_scope = 1

# Restrict unprivileged BPF
kernel.unprivileged_bpf_disabled = 1

# Disable unprivileged user namespaces
# Only enable if your applications do not need them
# kernel.unprivileged_userns_clone = 0

# Enable ASLR
kernel.randomize_va_space = 2

# Ignore ICMP broadcast requests
net.ipv4.icmp_echo_ignore_broadcasts = 1

# Enable reverse path filtering
net.ipv4.conf.all.rp_filter = 1
net.ipv4.conf.default.rp_filter = 1

# Disable accepting ICMP redirects
net.ipv4.conf.all.accept_redirects = 0
net.ipv4.conf.default.accept_redirects = 0

# Disable sending ICMP redirects
net.ipv4.conf.all.send_redirects = 0
net.ipv4.conf.default.send_redirects = 0
```
> Press `Ctrl + S` to `save` and `Ctrl + X` to `exit`

- Apply Changes
```bash
sudo sysctl --system
```

<br>

---

<br>

## Step 13. Snapper + grub-btrfs Atomic Rollback System

> This gives you Fedora Atomic / NixOS-style rollbacks on top of your existing btrfs layout (`@`, `@home`, `@cache`, `@log`). Every `pacman` transaction from here on automatically creates a bootable restore point — no manual snapshotting needed for normal use.

## For UEFI mode

### Step 13.1. Install the packages
```bash
sudo pacman -S --noconfirm snapper grub-btrfs inotify-tools snap-pac
```
- `snapper` — creates and manages the snapshots
- `grub-btrfs` — adds a "snapshots" submenu to GRUB so you can boot into any snapshot
- `snap-pac` — automatically triggers a snapshot before and after every pacman transaction
- `inotify-tools` — required by the `grub-btrfsd` daemon that watches for new snapshots

<br>

### Step 13.2. Create a dedicated `@snapshots` subvolume
> Your original partitioning (Step 5) didn't create a subvolume for snapshots, so add one now. This must be a sibling of `@`, not nested inside it, or recursive snapshotting will break.
```bash
# Temporarily mount the top-level (unnamed) subvolume of the btrfs filesystem
sudo mkdir -p /mnt/btrfs-root
sudo mount -o subvol=/ /dev/nvme0n1p3 /mnt/btrfs-root

# Create the new subvolume as a sibling of @, @home, @cache, @log
sudo btrfs subvolume create /mnt/btrfs-root/@snapshots

# Unmount, we're done with the top-level view
sudo umount /mnt/btrfs-root
```

<br>

### Step 13.3. Mount `@snapshots` at `/.snapshots`
```bash
sudo mkdir -p /.snapshots

# 1. List Block Devices and find your BTRFS partition:

# 2. Add your correct entry to fstab
# Once you have copied that UUID, substitute it into the command below (replace YOUR-ACTUAL-UUID with your actual UUID string):
echo "UUID=YOUR-ACTUAL-UUID /.snapshots btrfs rw,noatime,compress=zstd:3,ssd,discard=async,space_cache=v2,subvol=@snapshots 0 0" | sudo tee -a /etc/fstab

# 3. Reload systemd and mount
sudo systemctl daemon-reload
sudo mount /.snapshots

# 5. Verification
# Check if the output line includes your current UUID and subvol=@snapshots parameters
tail -n 1 /etc/fstab
findmnt /.snapshots
```

<br>

### Step 13.4. Initialize the snapper config
> `snapper create-config` wants to create its own `.snapshots` subvolume, so we let it create one, then swap in the one we already mounted.
```bash
# 1. Remove the empty directory (if it exists) to ensure a clean mount point
sudo umount /.snapshots
sudo rm -rf /.snapshots

# 2. Generate the root config (Snapper will automatically create a default /.snapshots subvolume)
sudo snapper -c root create-config /

# 3. Delete the automatically generated subvolume so we can replace it with our @snapshots subvolume
sudo btrfs subvolume delete /.snapshots

# 4. Recreate the mount point directory
sudo mkdir -p /.snapshots

# 5. Mount all filesystems listed in /etc/fstab (mounts @snapshots to /.snapshots)
sudo mount -a

# 6. Apply strict permission settings
sudo chmod 750 /.snapshots



# Troubleshoot
# If it output error: Failed to set locale, open the locale configuration file
sudo nano /etc/locale.gen

# Uncomment your desired locale by remove # at the begining of the locale line
en_US.UTF-8 UTF-8

# Generate the locale
sudo locale-gen

# If it output error: Creating config failed (subvolume already covered).
# Replace the /etc/conf.d/snapper file with these following lines to reset the configs
# This error is caused by existing value written into the config file
# Enter the config file
sudo nano /etc/conf.d/snapper

# Copy and paste these following lines into the config file
## Path: System/Snapper

## Type:        string
## Default:     ""
# List of snapper configurations.
SNAPPER_CONFIGS=""
```

<br>

### Step 13.5. Tune snapshot retention (optional but recommended)
```bash
sudo nano /etc/snapper/configs/root
```
- Set these values:
```
TIMELINE_CREATE="yes"
TIMELINE_LIMIT_HOURLY="5"
TIMELINE_LIMIT_DAILY="7"
TIMELINE_LIMIT_WEEKLY="4"
TIMELINE_LIMIT_MONTHLY="3"
```
> Note: Ctrl + O, Enter, then Ctrl + X to save and exit.

- Enable the timers that create and clean up timeline snapshots:
```bash
sudo systemctl enable --now snapper-timeline.timer
sudo systemctl enable --now snapper-cleanup.timer
```

<br>

### Step 13.6. Wire snapshots into GRUB
```bash
# Auto-regenerates grub.cfg whenever a new snapshot is created
sudo systemctl enable --now grub-btrfsd

# Build the initial snapshot submenu (your EFI is at /boot)
sudo grub-mkconfig -o /boot/grub/grub.cfg
```
> From this point on, `grub-btrfsd` watches `/.snapshots` and regenerates `/boot/grub/grub.cfg` automatically every time `snap-pac` creates a snapshot. You don't need to re-run `grub-mkconfig` manually going forward.

<br>

### Step 13.7. (Optional) Track `/home` separately
> Because `@home` is its own subvolume, the root config above does **not** cover it — a system rollback won't touch your personal files, which is usually what you want. If you'd also like undo history for `/home`:
```bash
sudo snapper -c home create-config /home
```
> It shares the same `snapper-timeline.timer` and `snapper-cleanup.timer` already enabled above.

<br>

### Step 13.8. Make the snapshot submenu easy to find and keep it short
> grub-btrfs always nests snapshots inside a submenu — there's no supported config option to fully flatten them onto the main GRUB page (this isn't exposed by the tool, despite some guides online claiming otherwise). What you *can* do is name the submenu clearly and keep it short so it's fast to use:
```bash
sudo nano /etc/default/grub-btrfs/config
```
> Give the submenu a distinct name so it stands out on the boot screen:
```
GRUB_BTRFS_SUBMENUNAME="Rollback to Snapshot"
```
> Cap how many snapshots populate the menu, so it doesn't get flooded over time (timeline snapshots accumulate fast with the hourly/daily retention enabled in Step 13.5):
```
GRUB_BTRFS_LIMIT="10"
```
> Save (Ctrl + O, Enter) and exit (Ctrl + X), then regenerate GRUB once to apply it:
```bash
sudo grub-mkconfig -o /boot/grub/grub.cfg
```
> From now on `grub-btrfsd` keeps this configuration applied automatically as new snapshots are created — no need to repeat this step. In practice, this means one extra Enter press at boot to open the submenu, then pick your snapshot — there's no safe way around that extra step without hand-patching a file that pacman will overwrite on the next `grub-btrfs` update.

<br>

### How to use it day to day

**List snapshots:**
```bash
sudo snapper -c root list
```

**Take a manual snapshot before something risky** (e.g. before Step 10's Nvidia driver install, or before a `yay -Syu`):
```bash
sudo snapper -c root create --description "new regular snapshot"
```

> Boot into a snapshot to inspect it (non-destructive, read-only):
> Reboot → in the GRUB menu select `Arch Linux snapshots` → pick the timestamped entry.

**Actually roll back to a snapshot** (your current state is preserved as a new snapshot first, so this is non-destructive):
```bash
sudo snapper -c root list          # find the snapshot number, e.g. 42
sudo snapper -c root rollback 42
systemctl reboot
```

**Diff what changed between two snapshots:**
```bash
sudo snapper -c root status 40..42
```

> SAFE:
> Boot snapshot → inspect
> 
> DESTRUCTIVE:
> snapper rollback → change system state
>
> No changes are needed to any pacman/yay commands elsewhere in this guide — `snap-pac` hooks into pacman transactions automatically, including AUR builds installed via `yay` since it calls pacman under the hood.

<br>

### If unable to boot into system
> Boot into `arch linux installation environment` with your `bootable usb` which boot `arch linux iso`
```
# 1. Mount your main @ subvolume to /mnt
mount -o subvol=@ /dev/nvme0n1p3 /mnt

# 2. Ensure snapshot & EFI mount points exist inside /mnt
mkdir -p /mnt/.snapshots
mkdir -p /mnt/boot/efi

# 3. Mount the snapshots subvolume and EFI partition
mount -o subvol=@snapshots /dev/nvme0n1p3 /mnt/.snapshots
mount /dev/nvme0n1p1 /mnt/boot/efi

# 4. Chroot into your actual system
arch-chroot /mnt

# 5. List and restore your target snapshot
sudo snapper -c root list
sudo snapper -c root rollback <snapshot_number>

# 6. Exit chroot, unmount cleanly, and reboot
exit
umount -R /mnt
reboot
```
