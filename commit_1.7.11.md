# Commit Notes - v1.7.11

**Date:** 12/05/2026
**Author:** midnightstockton
**Branch:** main
**Tag:** v1.7.11

## Summary

Bugfix release from a Windwalker Monk player report (#174). Invoke Xuen is a Conduit of the Celestials hero talent, so it is now talent-gated and no longer flagged as never used on builds without it.

## Changed Files

- `Specs/Monk.lua` - Windwalker: Invoke Xuen (123904) gets `talentGated = true`; priority note marks it as Conduit of the Celestials
- `MidnightSensei.toc` - version bump 1.7.10 -> 1.7.11
- `Core.lua` - `Core.VERSION` fallback bump; new v1.7.11 `Core.CHANGELOG` entry
- `RELEASE_NOTES_1.7.11.md` - new release notes
- `ISSUE_ww_invoke_xuen_untalented.md` - new issue file

## Commits

```
fix(monk): talent-gate Windwalker Invoke Xuen (Conduit of the Celestials only)
chore: bump version to 1.7.11
```
