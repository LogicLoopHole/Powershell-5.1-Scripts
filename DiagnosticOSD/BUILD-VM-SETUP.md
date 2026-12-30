# DiagnosticOSD — Build VM Setup Runbook

Stands up a build VM that runs `Build-DiagnosticOSD-WinPE.ps1` against `C:\DiagOSD-Build\USB-Stage`.
Written for the net-new 25H2 build VM (2026-12-28 separation decision); the old build VM remains
the A/B reference until media from this one passes a full deployment proof.

## 1. Install Windows

1. Create the VM (UEFI) and boot a validated ISO. If Setup blocks on the hardware check:
   `Shift+F10`, the five LabConfig keys from CAPTURE-GUIDE step 1.
2. Name the computer `DiagOSD-Build`: the deploy-time sync resolves
   `\\DiagOSD-Build.<domain>\USB-Stage$` by hostname (`10-Sync-Content.ps1:32`).
3. Patch via Windows Update and join the domain; nothing on this box is ever captured.

## 2. Stage content

1. Copy the repo's `DiagnosticOSD\USB-Stage\*` to `C:\DiagOSD-Build\USB-Stage\`.
2. Copy the validated capture WIM to `C:\DiagOSD-Build\USB-Stage\OS\install.wim`
   (CAPTURE-GUIDE.md covers producing one).
3. Copy `Scripts\Build-DiagnosticOSD-WinPE.ps1` to `C:\DiagOSD-Build\Scripts\`.

## 3. Install the ADK

1. ADK installer, then the WinPE add-on, same release. Tested: **10.1.26100.9457 (September
   2026)**; download from https://learn.microsoft.com/en-us/windows-hardware/get-started/adk-install
2. Select Deployment Tools and Windows Preinstallation Environment only; amd64 in the add-on.
3. Verify both paths exist:

```
Test-Path "C:\Program Files (x86)\Windows Kits\10\Assessment and Deployment Kit\Windows Preinstallation Environment\copype.cmd"
Test-Path "C:\Program Files (x86)\Windows Kits\10\Assessment and Deployment Kit\Windows Preinstallation Environment\amd64\WinPE_OCs"
```

## 4. Boot drivers (optional)

Extract per README "Extracting Boot Drivers from SCCM" into
`C:\DiagOSD-Build\ExtractedBootDrivers`. Without them the builder warns and skips.

## 5. Share the staging tree

Share `C:\DiagOSD-Build\USB-Stage` as `USB-Stage$`; it is the deploy-time sync source
(`10-Sync-Content.ps1`, currently DevMode-skipped). Verify from another machine:
`dir \\DiagOSD-Build.<domain>\USB-Stage$\OS\install.wim`

## 6. Build the deploy USB

1. `F:` and `N:` free, stick attached, then from an elevated PowerShell session (console or
   ISE) run `C:\DiagOSD-Build\Scripts\Build-DiagnosticOSD-WinPE.ps1`.
2. Answer the disk prompt: the OS disk is excluded from the list; a non-USB BusType asks for
   a typed YES.
3. "Expected 14" package count may drift on a newer ADK: warning only.
4. The builder's verify is existence-only, so prove what shipped:

```
dism /Get-WimInfo /WimFile:N:\OS\install.wim
Get-FileHash N:\OS\install.wim
Get-FileHash C:\DiagOSD-Build\USB-Stage\OS\install.wim
```

   WimInfo shows `Name: DiagnosticOSD`; the hashes must match.
