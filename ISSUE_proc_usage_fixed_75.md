## [Bug] Proc Usage stuck at 75 when proc data is unavailable, capping Enhancement Shaman at ~92

**Description:** Reported by a user: Enhancement Shaman's Proc Usage score was always 75. Since 12.0 the Maelstrom Weapon (187880) aura can't be read, so it is never detected, and `ScoreProcUsage` returned a fixed fallback of 75. With Proc Usage at 30% weight, this capped Enhancement at about 92 even with 100 in every other component (reporter's fight: Activity 100, Cooldowns 100, Resource 100, Proc 75 = 92).

**Context:** `ScoreProcUsage` in `Analytics/Scoring.lua` returned 75 whenever there was no proc data. The weighted-score builder already supports excluding components that return nil (healer efficiency uses this), but proc scoring never used it.

**Fix:** `ScoreProcUsage` now returns nil when no proc data was collected. The component is left out of the grade and its weight is spread across the other components. The Proc Usage row is also omitted from the Component Scores list for that fight. This applies to every spec with a Proc Usage weight whose proc doesn't register in a given fight, not just Enhancement.

**Steps to reproduce (before fix):** Play Enhancement Shaman with strong play in every category - final score tops out around 92 with Proc Usage showing 75.
