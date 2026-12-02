# Retail 12.1.7 compatibility review

Reviewed December 2, 2026. Target: Retail 12.1.7 (UI source build 71240). Previous supported version retained: 12.1.5.

## Source and baseline

Approved CurseForge 1.0.1: https://www.curseforge.com/wow/addons/vaultscan/files/9356757 . All five downloaded runtime files matched the installed Retail addon byte for byte. GitHub master before update: e1c087698a66edd77b5760a93013c892dad80842, with development version metadata. No local Git repository was modified or reset.

Blizzard update announcement: https://worldofwarcraft.blizzard.com/en-us/news/24317679/midnight-echoes-of-the-worldcore-arrives-on-december-1

Blizzard UI source mirror pinned to 12.1.7 build 71240: https://github.com/Gethe/wow-ui-source/tree/b742986394310dcfa430a38362b9a36bd3b30d4e

Reviewed generated BankDocumentation.lua (CanViewBank / FetchDepositedMoney), SpellDocumentation.lua (GetSpellCooldown / IsSpellUsable / GetSpellInfo), SpellBookDocumentation.lua (IsSpellKnown), SimpleFrameAPIDocumentation.lua (SetResizeBounds), and Blizzard_FrameXML/SecureTemplates.xml (InsecureActionButtonTemplate). GetAverageItemLevel remains referenced by the Mainline PaperDollFrame in this source revision.

The cooldown API is marked SecretWhenCooldownsRestricted. Existing code caught errors from the API invocation but subsequently inspected/arithmetic-processed its result outside that protected call. The patch skips combat reads and checks issecretvalue before table field access and arithmetic. Unknown cooldowns no longer appear ready; player-triggered action template and actual cast-event confirmation remain in place.

## Automated checks

All four runtime Lua files parse as Lua 5.1. Mocked execution checks cover secret cooldown container/fields, API errors, missing API, combat short-circuit, zero ready cooldown and active cooldown. Database regression tests cover estimated-to-verified upgrade, valid accessible zero, closed bank cache preservation, immutable verified daily entries, next-day trust expiry and status-less legacy history.

## In-game smoke test still required

1. On Retail 12.1.7, enable Lua errors and open `/vaultscan`. Check roster, sorting, totals and graph.
2. Check portal tooltip outside combat, on cooldown and during combat. No Lua/blocked-action errors; normal cast should still summon the bank and close only after confirmation.
3. Open a bank; use `/vsbankdebug` to confirm a viewable successful scan upgrades today's estimate while preserving older history.
4. Use `/reload`, relog and another character to verify saved records persist.

No in-game success is claimed by this static/mocked review. No SavedVariables were edited and no database migration is introduced. Rollback: reinstall the previously approved 1.0.1 package; retain SavedVariables. The live AddOns installation was not overwritten by packaging.
