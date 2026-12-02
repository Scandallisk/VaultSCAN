# VaultSCAN Retail 1.0.2

- Add Retail 12.1.7 compatibility metadata (interface 120107), retaining Retail 12.1.5 (120105).
- Avoid inspecting portal cooldown values in combat or when the game marks them secret.
- Dim the portal shortcut and explain unavailable cooldown information rather than treating an unreadable cooldown as ready.
- Keep confirmed-cast window closing, passive bank checks, Estimated/Verified history and existing SavedVariables intact.
- Synchronize displayed version text to 1.0.2.

Based on the approved CurseForge Retail 1.0.1 package (file 9356757), byte-identical to the owner's installed source before this update. This is Retail only; VaultSCAN Forever is unchanged.

Validation: Lua 5.1 parsing; mocked secret/error/missing/active/ready/combat cooldown scenarios; Estimated-to-Verified daily upgrade; accessible bank zero; closed-bank cache protection; verified observation immutability; day rollover; legacy history preservation. Relevant APIs and action template reviewed against Blizzard UI source 12.1.7 build 71240. These checks do not replace an in-game 12.1.7 smoke test.
