Put Secure Boot into "Setup Mode" via BIOS
`# bootctl status | grep "Secure Boot"`
```
...
Secure Boot: disabled (setup)
...
```

```
# pacman -S sbctl
# sbctl create-keys
# sbctl enroll-keys
# sbctl sign -s /boot/EFI/BOOT/BOOTX64.EFI
# sbctl sign -s /boot/EFI/Linux/arch-linux.efi
# sbctl sign -s /boot/EFI/Linux/arch-linux-fallback.efi
# sbctl sign -s -o /usr/lib/systemd/boot/efi/systemd-bootx64.efi.signed /usr/lib/systemd/boot/efi/systemd-bootx64.efi
```

Add `lockdown=integrity` to `/etc/kernel/cmdline`

```
# systemd-cryptenroll --tpm2-device=list
# systemd-cryptenroll /dev/sda3 --recovery-key
# systemd-cryptenroll /dev/sda3 --wipe-slot=empty --tpm2-device=auto

> /etc/crypttab.initramfs
root  UUID=XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX  none  tpm2-device=auto

# mkinitcpio -P
``

