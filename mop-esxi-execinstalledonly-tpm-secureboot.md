# MOP: Enable execInstalledOnly Enforcement with TPM and Secure Boot (ESXi)

## Purpose

Harden an ESXi host so VMkernel only executes binaries that were packaged in signed VIBs installed on the host (`execInstalledOnly`), with the configuration protected by TPM-backed encryption and UEFI Secure Boot enforcement.

## Why

By default, an attacker who gains host access may try to run unsigned or modified binaries on ESXi. With `execInstalledOnly` set to `TRUE`, VMkernel refuses to execute anything that is not part of a signed, installed VIB. Combined with Secure Boot (only signed boot code runs) and TPM-backed configuration encryption (the setting cannot be silently tampered with offline), this closes a common persistence path on the host.

## Prerequisites

- ESXi 8.0 host with a TPM 2.0 chip present and enabled in firmware
- UEFI Secure Boot capable firmware, with Secure Boot enabled
- Host in maintenance mode or a maintenance window (a reboot is required)
- vCenter or direct host access with administrator privileges
- Verified backup / host profile export before changing host security settings
- Confirm no unsigned third-party VIBs or custom agents are required on the host — they will stop executing

## Order of operations (important)

Secure Boot enforcement must be activated **before** TPM enforcement of `execInstalledOnly` can be enabled. Do not skip ahead.

## Procedure

### 1. Check current state

On the host shell:

```bash
esxcli system settings encryption get
```

Note the current values of:

- `Require Secure Boot`
- `Require Executables Only From Installed VIBs`
- TPM / encryption mode fields

Also confirm Secure Boot is enabled in the host firmware (UEFI setup) and the host booted with it active.

### 2. Enable UEFI Secure Boot enforcement

If Secure Boot is not yet enforced:

```bash
esxcli system settings encryption set --require-secure-boot=TRUE
```

Reboot the host and confirm it boots cleanly with Secure Boot active.

### 3. Enable execInstalledOnly

```bash
esxcli system settings encryption set --require-exec-installed-only=TRUE
```

(Exact flag spelling follows the host's ESXi build — check `esxcli system settings encryption set --help` on the host before running, and use the option that maps to "Require Executables Only From Installed VIBs".)

Reboot the host if prompted / to apply the setting.

### 4. Verify

```bash
esxcli system settings encryption get
```

Expected:

- `Require Secure Boot: true`
- `Require Executables Only From Installed VIBs: true`

Then verify normal operations still work:

- Host reconnects to vCenter and exits maintenance mode cleanly
- VMs power on
- Required agents (backup, monitoring) that run as VIBs are running
- No new warnings in the host Events / `vmkernel.log` about blocked executables

## Rollback

1. Put the host in maintenance mode.
2. Disable the enforcement:

   ```bash
   esxcli system settings encryption set --require-exec-installed-only=FALSE
   ```

   (Use the flag spelling shown by `--help` on the host.)
3. Reboot and verify with `esxcli system settings encryption get` that `Require Executables Only From Installed VIBs` is `false`.
4. Only disable Secure Boot enforcement as a separate, deliberate change — it protects more than this one setting.

## Common mistakes

- Enabling `execInstalledOnly` before Secure Boot enforcement — TPM enforcement will not activate in that order.
- Forgetting unsigned third-party agents/scripts on the host; they stop running after enforcement.
- Verifying only the setting value and not VM power-on / agent health after reboot.
- Applying to one host and assuming the cluster is covered — this is a per-host setting; use host profiles / configuration management for fleet consistency.
- No host profile / config backup before the change, making rollback slower than it needs to be.

## References

- Broadcom vSphere Security documentation: Enable or Disable the execInstalledOnly Enforcement for a Secure ESXi Configuration — https://techdocs.broadcom.com/us/en/vmware-cis/vsphere/vsphere/8-0/vsphere-security/securing-esxi-hosts/securing-the-esxi-configuration/managing-a-secure-esxi-configuration/enable-or-disable-the-execinstalledonly-enforcement-for-a-secure-esxi-configuration.html
