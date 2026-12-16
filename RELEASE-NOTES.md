# VaultSCAN Forever 1.0.2

Fixes character data failing to refresh when Forever returns an empty realm name. Characters are identified across merged realms by GUID; existing saved characters and history are preserved.

- Removed the Realm column and realm reporting.
- Added delayed login retries and `/vaultscan refresh`.
- Protected saved levels from temporary lower readings and improved `/vsdebug` diagnostics.
- Retained full names when the live surname is unavailable and used a unique full-name/class fallback when GUIDs are unavailable.

Download **VaultSCAN-Forever-1.0.2.zip** and extract its `VaultSCAN` folder into `World of Warcraft/_forever_/Interface/AddOns/`. Restart for a new installation, or `/reload` after updating. Log into each character to refresh its record. Do not delete SavedVariables.

Owner verified the corrected level, money, item level, played time and account total in-game. Lua 5.1 syntax and mocked identity, money, history and migration checks passed.

For Forever 1.60.1 / interface 16001. Offline characters retain their last observed values. The money graph preserves the first observation each day, so it may differ from current totals. No bank data is included. Retail is a separate release.

CurseForge: https://www.curseforge.com/wow/addons/vaultscan-forever/files/10347930
Website: https://kilobytes.dev/vaultscan/
