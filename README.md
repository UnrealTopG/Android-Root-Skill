# Universal Android Root Skill

A device-agnostic research skill for Android root compatibility, CVE intelligence,
firmware and boot-chain analysis, and guarded ADB workflows.

## What it does

- Detects connected Android devices through ADB.
- Identifies manufacturer, exact model/codename, SoC, Android build, kernel,
  security patch, and boot-chain properties.
- Researches current CVEs and OEM/chipset security advisories.
- Reviews public PoCs and root-method compatibility for Magisk, KernelSU,
  APatch, custom recoveries, kernels, and maintained ROMs.
- Produces a device-specific evidence-based report.
- Keeps read-only research autonomous while requiring explicit approval before
  bootloader unlocking, wiping, flashing, or other security-sensitive changes.

## Skill file

See [SKILL.md](./SKILL.md) for the complete agent instructions.

## Important

This skill does not guarantee that every Android device can be rooted.
Compatibility depends on the exact hardware variant, firmware, kernel,
bootloader policy, and patch level. It does not automatically execute unknown
exploits or perform destructive device modifications.
