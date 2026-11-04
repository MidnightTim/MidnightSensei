# MidnightSensei 1.7.10 Release Notes

Bugfix release based on an Enhancement Shaman player report. Fixes two spell tracking gaps for Enhancement and changes how Proc Usage is scored when proc data can't be detected, which was capping Enhancement grades around 92.

## Enhancement Shaman: Windstrike credited to Stormstrike

During Ascendance, Stormstrike becomes Windstrike, which uses a different spell ID. That ID was never linked to Stormstrike, so Windstrike casts showed up as untracked spells in the verify report and didn't count toward Stormstrike. Windstrike now counts as Stormstrike.

## Enhancement Shaman: Lightning Bolt and Tempest tracked

Lightning Bolt and its Stormbringer form, Tempest, were not tracked for Enhancement at all, even though they're the main single-target Maelstrom Weapon spenders. Both are now tracked. Lightning Bolt and Chain Lightning are treated as interchangeable spenders: using either one counts, so a single-target fight won't flag Chain Lightning as unused and an AoE fight won't flag Lightning Bolt.

## Scoring: Proc Usage excluded when no proc data is available

Some proc buffs can't be read in Midnight 12.0, including Enhancement's Maelstrom Weapon. When a proc was never detected, Proc Usage used to count as a flat 75. At Enhancement's 30% weight, that held the final grade to about 92 no matter how well the fight went. Proc Usage is now left out of the grade in that case, and its weight is spread across the other components. The Proc Usage line is also hidden from Component Scores for that fight. This applies to any spec with a Proc Usage weight when its proc doesn't register in a fight.
