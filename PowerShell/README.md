# PowerShell profile

This folder contains `Microsoft.PowerShell_profile.ps1`, which customizes PowerShell startup.

## Setup

1. Open PowerShell and run `Test-Path $PROFILE`.
2. If the profile folder does not exist, create it with `New-Item -ItemType Directory -Force (Split-Path $PROFILE)`.
3. Back up your current profile, then copy this file to the exact path shown by `$PROFILE`.
4. Close and reopen PowerShell. Only run scripts you have inspected and trust; review the profile before enabling it.

> **Tip:** Back up your current settings before replacing anything. App menus and config locations can change between versions, so check the official documentation if an option is missing.
