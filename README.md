# usbkey

PoC of `mkinitcpio` hook for Arch Linux. <br>
Unlocks LUKS cryptroot via USB keyfile with automatic header destruction on authentication failure. <br>
Full replacement for the standard `encrypt` hook.

## How It Works

The hook runs during early boot inside initramfs. It loads device-mapper, confirms physical presence at the keyboard, searches for a USB drive with a keyfile, and falls back to password entry. Failed authentication triggers irreversible LUKS header wipe via `cryptsetup luksErase`.

## Boot Flow


```
BOOT
 │
 ▼
[usbkey] loaded
 │
 ├─ export DM_DISABLE_UDEV=1
 ├─ modprobe dm-mod, dm-crypt
 │
 ▼
cryptroot already open? ──YES──▶ done (skip)
 │ NO
 ▼
CONFIRM (press 3 keys in 10s)
 │              │
 OK          TIMEOUT
 │              │
 ▼              ▼
find LUKS    find LUKS
 │              │       \
 OK           OK     NOT FOUND
 │              │        │
 │           WIPE      HALT
 │           HALT    (no wipe)
 ▼
try USB keyfile(s)
 │         │
 OK      FAIL
 │         │
BOOT    try password (3x)
          │         │
          OK      FAIL
          │         │
        BOOT     WIPE
                 HALT
```

## Installation

### 1. Backup LUKS Header

```bash
sudo cryptsetup luksHeaderBackup /dev/sdX3 \
    --header-backup-file ~/luks-header-backup-$(date +%Y%m%d).bin
```

### 2. Get LUKS UUID

```bash
sudo cryptsetup luksUUID /dev/sdX3
```

### 3. Prepare USB Keyfile

```bash
# Format USB with label
sudo mkfs.vfat -F 32 -n VIDEO_USB1 /dev/sdY1

# Generate keyfile
dd if=/dev/urandom of=/tmp/DSC_0001.jpg bs=4096 count=1

# Add to LUKS
sudo cryptsetup luksAddKey /dev/sdX3 /tmp/DSC_0001.jpg

# Copy to USB
sudo mount /dev/sdY1 /mnt
sudo cp /tmp/DSC_0001.jpg /mnt/
sudo umount /mnt
```

### 4. Edit Hook Config

Open `hooks_usbkey` and set your values:

```sh
_LABELS="VIDEO_USB1"
_KEYFILES="DSC_0001.jpg"
_UUID="your-luks-uuid-here"
```

### 5. Install Files

```bash
sudo cp hooks_usbkey /etc/initcpio/hooks/usbkey
sudo cp install_usbkey /etc/initcpio/install/usbkey
sudo chmod 755 /etc/initcpio/hooks/usbkey
sudo chmod 755 /etc/initcpio/install/usbkey
```

For debugging, use the debug version instead:

```bash
sudo cp hooks_usbkey_debug /etc/initcpio/hooks/usbkey
```

### 6. Edit mkinitcpio.conf

```bash
sudo nano /etc/mkinitcpio.conf
```

```
HOOKS=(base udev autodetect keyboard keymap modconf block usbkey filesystems fsck)
```

**Remove `encrypt`** — usbkey replaces it completely.

`keyboard` must be before `usbkey`. `block` must be before `usbkey`.

### 7. Rebuild Initramfs

```bash
sudo mkinitcpio -P
```

## Verification

Set your image path:

```bash
IMG=/boot/initramfs-linux.img
```

### Hook in image

```bash
sudo lsinitcpio $IMG | grep usbkey
# EXPECT: hooks/usbkey
```

### Required binaries

```bash
for bin in cryptsetup blkid mount umount stty dd readlink awk; do
    sudo lsinitcpio $IMG | grep -q "$bin" \
        && echo "OK: $bin" \
        || echo "MISSING: $bin"
done
```

### Required modules

```bash
for mod in dm-crypt dm-mod vfat fat nls_cp437 nls_iso8859 usb_storage; do
    sudo lsinitcpio $IMG | grep -q "$mod" \
        && echo "OK: $mod" \
        || echo "MISSING: $mod"
done
```

`dm-crypt` and `dm-mod` are critical. Without them, cryptsetup cannot create device-mapper mappings.

### Encrypt hook removed

```bash
sudo lsinitcpio $IMG | grep -c "hooks/encrypt"
# EXPECT: 0
```

### Syntax check

```bash
sudo busybox ash -n /etc/initcpio/hooks/usbkey && echo "syntax OK"
```

## Config Reference

All config is at the top of `hooks_usbkey`:

| Variable        | Default            | Description                         |
|-----------------|--------------------|-------------------------------------|
| `_LABELS`       | `VIDEO_USB1 ...`   | USB label(s), space-separated       |
| `_KEYFILES`     | `DSC_0001.jpg ...` | Keyfile name(s), matched to labels  |
| `_UUID`         | (must set)         | LUKS partition UUID                 |
| `_USB_WAIT`     | `10`               | Seconds to wait for each USB label  |
| `_UUID_WAIT`    | `5`                | Seconds to wait for UUID symlink    |
| `_PASS_TRIES`   | `3`                | Password attempts before wipe       |
| `_CONFIRM_SEC`  | `10`               | Confirm timeout in seconds          |
| `_CONFIRM_KEYS` | `3`                | Keypresses required to confirm boot |

## VM Testing Checklist

Run in order. Restore LUKS header between wipe tests.

| #  | Test                      | USB? | Action                        | Expected Result        |
|----|---------------------------|------|-------------------------------|------------------------|
| 1  | Normal keyfile boot       | YES  | Press 3 keys, USB has keyfile | Auto-decrypt, boot     |
| 2  | No USB, password OK       | NO   | Press 3 keys, enter password  | Password decrypt, boot |
| 3  | No USB, wrong password x3 | NO   | Press 3 keys, wrong pass x3  | WIPE + HALT            |
| 4  | Confirm timeout           | —    | Don't press keys for 10s     | WIPE + HALT            |
| 5  | Wrong UUID                | —    | Set garbage UUID, rebuild     | HALT (no wipe)         |
| 6  | Wrong keyfile on USB      | YES  | Put wrong file on USB         | Keyfile FAIL → password|

## Troubleshooting

### "Cannot initialize device-mapper"

`dm-mod` and `dm-crypt` modules not loaded. Verify `install_usbkey` contains `add_module dm-crypt` and `add_module dm-mod`. Rebuild and check:

```bash
sudo lsinitcpio $IMG | grep -E "dm-crypt|dm-mod"
```

### cryptsetup hangs after password entry

Missing `export DM_DISABLE_UDEV=1` in the hook. cryptsetup waits for udev to process the device-mapper event, but udev in initramfs is not listening. The release hook includes this fix.

### Confirm always times out (false wipe risk)

`keyboard` hook not before `usbkey` in HOOKS, or keyboard driver missing. The hook checks `/sys/class/input/event*` — if no input devices found, confirm is skipped to prevent false wipe.

```bash
sudo lsinitcpio $IMG | grep -E "hid|kbd"
```

### USB not found

USB enumeration slow or label mismatch. Increase `_USB_WAIT` or verify label:

```bash
sudo blkid | grep VIDEO_USB1
```

### Keyfile found but decrypt fails

Keyfile not enrolled in LUKS:

```bash
sudo cryptsetup open --test-passphrase /dev/sdX3 --key-file /path/to/keyfile; echo $?
# Must return 0
```

### UUID not found at boot

UUID changed after LUKS recreation. Verify and update:

```bash
sudo cryptsetup luksUUID /dev/sdX3
```

### System halts with no output

Boot with debug hook (`hooks_usbkey_debug`) to see every step. Or add `rd.break` to kernel cmdline in GRUB to drop to initramfs shell.

### Recovery after wipe

```bash
# Boot from archiso
sudo cryptsetup luksHeaderRestore /dev/sdX3 \
    --header-backup-file /path/to/luks-header-backup.bin
sudo cryptsetup luksDump /dev/sdX3
```

## Wipe Triggers

Only two conditions trigger LUKS header destruction:

1. **confirm_timeout** — no keypresses during confirm phase
2. **auth_exhausted** — all password attempts failed

Does NOT wipe on: USB not found, mount failure, keyfile mismatch, UUID missing. These fall through to password fallback or HALT without wipe.
