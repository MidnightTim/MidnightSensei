## [Bug] Enhancement Shaman: Lightning Bolt / Tempest not tracked

**Description:** Reported by a user: Lightning Bolt (188196) and Tempest (452201) are the main single-target Maelstrom Weapon spenders (Stormbringer), but Enhancement's rotationalSpells only had Chain Lightning. Both showed up under "OTHER SPELLS" in `/ms verify` (x2-x4 and x3-x5 per fight).

**Context:** Lightning Bolt was tracked for Elemental (with Tempest as an altId) but was never added to Enhancement.

**Fix:** Added Lightning Bolt (188196) to Enhancement rotationalSpells with `altIds = {452201}`, same approach as Elemental. Lightning Bolt and Chain Lightning now share an `orGroup`, so casting either one satisfies the Maelstrom spender check. Without this, a pure single-target fight would flag Chain Lightning as never used, and a pure AoE fight would flag Lightning Bolt.

**Steps to reproduce (before fix):** Play Enhancement (Stormbringer), enable `/ms verify`, spend Maelstrom Weapon on Lightning Bolt, then run `/ms verify report` - id=188196 and id=452201 listed under OTHER SPELLS.
