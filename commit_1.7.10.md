# Commit Notes - v1.7.10

**Date:** 11/04/2026
**Author:** midnightstockton
**Branch:** main
**Tag:** v1.7.10

## Summary

Bugfix release from an Enhancement Shaman player report. Windstrike now credits Stormstrike and Lightning Bolt/Tempest are now tracked for Enhancement. Proc Usage is excluded from the grade, instead of scoring a flat 75, when no proc data is collected.

## Changed Files

- `Specs/Shaman.lua` - Enhancement: Stormstrike altIds += 115356 (Windstrike); Lightning Bolt (188196, altIds={452201}) added to rotationalSpells; Lightning Bolt + Chain Lightning share orGroup "mwSpender"
- `Analytics/Scoring.lua` - `ScoreProcUsage` returns nil instead of 75 when no proc data is available
- `MidnightSensei.toc` - version bump 1.7.9 -> 1.7.10
- `Core.lua` - `Core.VERSION` fallback bump; new v1.7.10 `Core.CHANGELOG` entry
- `RELEASE_NOTES_1.7.10.md` - new release notes
- `ISSUE_enh_windstrike_not_credited.md`, `ISSUE_enh_lightning_bolt_untracked.md`, `ISSUE_proc_usage_fixed_75.md` - new issue files

## Commits

```
fix(shaman): credit Windstrike (115356) to Stormstrike during Ascendance
fix(shaman): track Lightning Bolt + Tempest for Enhancement, orGroup with Chain Lightning
fix(scoring): exclude Proc Usage instead of fixed 75 when no proc data is collected
chore: bump version to 1.7.10
```
