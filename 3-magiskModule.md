# Magisk and Magisk Modules

## What is Magisk
- Open-source tool to **root Android**.
- Roots **systemlessly**: it patches the boot image and does not touch the `/system` partition.
- Result: you get root, and can still hide it from apps (banking, etc.) and take OTA updates more easily.

## What is a Magisk Module
- A **zip file** that changes or adds things to Android **without editing system files**.
- Magisk overlays the module's files on top of the system at boot.
- Remove the module and the change is gone. The system stays clean.

## What modules can do
- Replace fonts, boot animation, audio configs
- Systemless hosts (ad blocking)
- Hide root (Zygisk-based modules)
- Run scripts at boot, tweak kernel/CPU settings
- Frameworks like LSPosed (for Xposed-style mods)

## Module structure
```
my-module/
├── module.prop        # id, name, version, author
├── customize.sh       # runs during install
├── post-fs-data.sh    # runs early at boot (blocking)
├── service.sh         # runs after boot
└── system/            # files that overlay /system
```

`module.prop` example:
```
id=my_module
name=My Module
version=v1.0
versionCode=1
author=Abhishek
description=Example module
```

## Install a module
1. Open the **Magisk app**.
2. **Modules → Install from storage** → pick the zip.
3. Reboot.

## Requirements
- Unlocked bootloader
- Magisk installed (patch `boot.img` with the Magisk app, then flash it)

## Risks
- Bad module can cause a **bootloop**. Fix: boot to safe mode or disable modules from recovery.
- Unlocking the bootloader may void warranty and wipes data.
- Some banking and payment apps check integrity (Play Integrity) and may refuse to work on rooted devices.
- Install modules only from trusted sources.