# Automatic Boot with Disk Encryption

If you chose to encrypt your drive while installing Fedora (either KDE or GNOME), you'll need to enter the disk encryption password during every bootup.

If your machine has TPM 2.0 support, you can configure it so that the disk is decrypted automatically on bootup instead of entering the password every time.

> [!IMPORTANT]
> Security Notice: Enabling automatic decryption during bootup adds a potential security risk.  Your drive will remain encrypted which adds protection for the drive itself being stolen.  However, if your machine such as a laptop is stolen, others will be able to load into the OS.

## Fedora

### Verify TPM and Secure Boot is available

1. Run

    ```
    systemd-analyze has-tpm2
    ```

    It should return output similar to:

    ```
    yes
    +firmware
    +driver
    +system
    +subsystem
    +libraries
        +libtss2-esys.so.0
        +libtss2-rc.so.0
        +libtss2-mu.so.0
    ```

    **yes** is the most important, meaning that the machine has TPM 2.0 support

1. Run

    ```
    mokutil --sb-state
    ```

    It should return `SecureBoot enabled`.  If it doesn't, you should enable Secure Boot in your BIOS settings if your machine supports it

### Find your encrypted partition

Run

```
lsblk -f
```

It should return output similar to:

```
NAME                       FSTYPE      FSVER LABEL  UUID                                 FSAVAIL FSUSE% MOUNTPOINTS
nvme0n1
├─nvme0n1p1                vfat        FAT32        55CE-9BAB                             578.7M     3% /boot/efi
├─nvme0n1p2                ext4        1.0          6dceed6c-08eb-4892-99e3-6c34bcfd2326    1.4G    22% /boot
└─nvme0n1p3                crypto_LUKS 2            9ff9d9b7-dc2a-4fe4-8761-ab64d2eadd44
  └─luks-9ff9d9b7-dc2a-4fe4-8761-ab64d2eadd44
                           btrfs             fedora d157f328-67c9-4047-8197-c135539a392d   22.4G    39% /home
                                                                                                        /
sr0
zram0                      swap        1     zram0  1dc5eae9-929c-4584-ab12-ba51da5d6ce3                [SWAP]
```

The partition with `crypto_LUKS` is your encrypted partition.

> [!IMPORTANT]
> **The following steps assume the encrypted LUKS partition is /dev/nvme0n1p3.  Replace with your actual partition if necessary.**

### Back up the LUKS header

1.
    ```
    sudo cryptsetup luksHeaderBackup /dev/nvme0n1p3 \
    --header-backup-file /root/luks-nvme0n1p3-header.img
    ```
2. Copy the `/root/luks-nvme0n1p3-header.img` file to a secure external storage location such as an external drive or NAS.  It will be used in case of disaster recovery.

#### Set up automatic decryption with TPM

> [!CAUTION]
> **The commands in this section have the potential to break your system.  Make sure you understand each command before running.**

1. ```
    sudo systemd-cryptenroll \
        --tpm2-device=auto \
        --tpm2-pcrs=7 \
        /dev/nvme0n1p3
    ```
    1. Enter your disk encryption password when prompted
1. ```
    sudo systemd-cryptenroll /dev/nvme0n1p3
   ```
    1. The output should show a tpm2 entry alongside your existing password entry
1. ```
    sudo cp /etc/crypttab /etc/crypttab.bak
    ```
1. ```
    sudo nano /etc/crypttab
    ```
    1. Add `,x-initrd.attach,tpm2-device=auto` to the end of the line and save
1. ```
    dracut --list-modules | grep -E 'tpm2|systemd-cryptsetup'
    ```
    1. If tmp2-tss is listed
    1. ```
        echo 'add_dracutmodules+=" tpm2-tss "' | \
            sudo tee /etc/dracut.conf.d/tpm2.conf
        ```
1. ```
    sudo dracut --force
    ```
1. If all commands complete successfully, reboot your machine.  You should not be prompted for your disk encryption password on boot up and it should load your OS successfully

## Linux Mint

### Verify TPM and Secure Boot is available

1. Run

    ```
    systemd-creds has-tpm2
    ```

    It should return output similar to:

    ```
    yes
    +firmware
    +driver
    +system
    +subsystem
    +libraries
    ```

    **yes** is the most important, meaning that the machine has TPM 2.0 support

1. Run

    ```
    mokutil --sb-state
    ```

    It should return `SecureBoot enabled`.  If it doesn't, you should enable Secure Boot in your BIOS settings if your machine supports it

### Find your encrypted partition

Run

```
lsblk -f
```

It should return output similar to:

```
NAME                       FSTYPE      FSVER LABEL  UUID                                 FSAVAIL FSUSE% MOUNTPOINTS
nvme0n1
├─nvme0n1p3                vfat        FAT32        55CE-9BAB                             578.7M     3% /boot/efi
├─nvme0n1p3                ext4        1.0          6dceed6c-08eb-4892-99e3-6c34bcfd2326    1.4G    22% /boot
└─nvme0n1p3                crypto_LUKS 2            9ff9d9b7-dc2a-4fe4-8761-ab64d2eadd44
  └─luks-9ff9d9b7-dc2a-4fe4-8761-ab64d2eadd44
                           btrfs             fedora d157f328-67c9-4047-8197-c135539a392d   22.4G    39% /home
                                                                                                        /
sr0
zram0                      swap        1     zram0  1dc5eae9-929c-4584-ab12-ba51da5d6ce3                [SWAP]
```

The partition with `crypto_LUKS` is your encrypted partition.

> [!IMPORTANT]
> **The following steps assume the encrypted LUKS partition is /dev/nvme0n1p3.  Replace with your actual partition if necessary.**

### Back up the LUKS header

1.
    ```
    sudo cryptsetup luksHeaderBackup /dev/nvme0n1p3 \
    --header-backup-file /root/luks-nvme0n1p3-header.img
    ```
2. Copy the `/root/luks-nvme0n1p3-header.img` file to a secure external storage location such as an external drive or NAS.  It will be used in case of disaster recovery.

### Set up automatic decryption with TPM

> [!CAUTION]
> **The commands in this section have the potential to break your system.  Make sure you understand each command before running.**

1. ```
    sudo clevis luks bind -d /dev/nvme0n1p3 \
        tpm2 '{"pcr_bank":"sha256","pcr_ids":"7"}'
    ```
    1. Enter your disk encryption password when prompted

1. ```
    sudo clevis luks list -d /dev/nvme0n1p3
   ```
    1. The output should show a tpm2 entry similar to:
        ```
        1: tpm2 '{"hash":"sha256","key":"ecc","pcr_bank":"sha256","pcr_ids":"7"}'
        ```

1. ```
    sudo update-initramfs -u -k all
    ```
1. ```
    lsinitramfs /boot/initrd.img-$(uname -r) | grep clevis
    ```
    1. You should see Clevis scripts and executables similar to:
        ```
        scripts/local-bottom/clevis
        scripts/local-top/clevis
        usr/bin/clevis
        usr/bin/clevis-decrypt
        usr/bin/clevis-decrypt-null
        usr/bin/clevis-decrypt-sss
        usr/bin/clevis-decrypt-tang
        usr/bin/clevis-decrypt-tpm2
        usr/bin/clevis-luks-common-functions
        usr/bin/clevis-luks-list
        usr/bin/clevis-luks-unlock
        ```
1. If all commands complete successfully, reboot your machine.  You should not be prompted for your disk encryption password on boot up and it should load your OS successfully.