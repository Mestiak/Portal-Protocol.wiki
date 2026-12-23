# Stats Modal

The **Stats** button on a log card opens the combat analysis modal. It is the deepest view in Portal Protocol: per-player damage and boon data, defense and support summaries, phase breakdowns, and encounter-specific mechanics for supported bosses.

The modal uses the full Elite Insights (EI) JSON when the log has it. If the log only has a saved Wingman summary, you get the summary-only view instead (see [Summary-only logs](#summary-only-logs)).

## Tab layout

The top tab strip changes with the encounter:

| Encounter | Tabs |
|-----------|------|
| **Cerus / Temple of Febe** | Statistics, Boon Uptime, Defense, Support, Shadows, Orbs, Empowered |
| **Harvest Temple** | Boon Uptime, Defense, Support, Revealed |
| **Vale Guardian** | Boon Uptime, Defense, Support, Teleports |
| **Deimos** | Boon Uptime, Defense, Support, Oils |
| **Dhuum (CM)** | Boon Uptime, Defense, Support, Pick Ups |
| **Statues of Darkness** | Boon Uptime, Defense, Support, Stun Overrides |
| **Ura** | Boon Uptime, Defense, Support, Shards |
| **Aetherblade Hideout (CM)** | Boon Uptime, Defense, Support, Exposed |
| **Other bosses** | Boon Uptime, Defense, Support |

Notes:

- **Statistics** is a Cerus-only tab. Non-Cerus logs open on **Boon Uptime**; Cerus opens on **Statistics**.
- Cerus **Shadows**, **Orbs**, and **Empowered** appear only when the log contains the relevant data. A Cerus log with no shadows/orbs/empowered phases still gets the generic tabs.
- **Revealed** is available for Harvest Temple logs. If the parser found no stealth-break data, the tab shows “No Revealed breaks detected” rather than an empty table.
- Encounter tabs are single-log views. The same Cerus dashboard is also used by the multi-log Cerus Mechanics view in Analytics, but the Stats modal always passes a single log.

## Shared controls

### Phase selector

Most tabs show a row of phase chips:

- **Full Fight** is the default.
- Choosing a phase switches the table, cards, and summaries to that phase.
- **Breakbars** toggles breakbar phases on and off. Breakbars are still included in the default full-fight view.
- The phase selector is present on Boon Uptime, Defense, Support, and Cerus Statistics. It is not present on the Cerus Shadows/Orbs/Empowered drill-downs.

### Per 10 min

The **Defense** tab has a **Per 10 min** toggle. It rescales damage-taken, barrier, and damage numbers to a 600-second rate using the selected phase duration. Other tabs show raw values.

### Data sources

- **DPS, cleave, and boss HP** come from the uploaded log / dps.report summary.
- **Boon uptime, defense, support, and mechanics** come from the local Elite Insights JSON, including the parsed mechanic events.
- A dps.report-only log may have less detail than a local EI parse. If the app only has a Wingman summary, phase and mechanic tabs are unavailable.

---

## Boon Uptime

The default table for non-Cerus logs and one of the core tabs for Cerus.

### What the table shows

Each row is a player:

- **Player** — toon name, account, profession icon, squad/subgroup badge, and any provider-generation icons.
- **DPS** — damage to boss target(s), power + condition.
- **Cleave** — total damage to everything, power + condition.
- **Boon columns** — uptime percentage for each visible boon. Boons with stacks show stack counts instead of a percentage.
- **Subgroup totals** — one row per subgroup with the group’s DPS, cleave, and boon totals.
- **Total** — grand total for the current filter, with player count.

### Controls

- **Sort** — click any header to sort; click again to reverse. Player, DPS, and Cleave are sortable.
- **Resize** — drag the handle at the right edge of the Player, DPS, or Cleave column. Arrow keys also nudge the selected column.
- **Subgroup chips** — **All** or **Sub N** filters the table to one subgroup.
- **Collapse/expand** — use the arrow next to a subgroup total to hide or show that subgroup’s player rows.
- **Boon picker** — **Boons (N)** opens a checklist of every boon. Choose which columns are visible; N is the number currently shown.
- **Provider icons** — small icons appear under a player’s name when that player generated Quickness or Alacrity for the group in the selected phase. Hover an icon for the exact generation percentage.
- **Cerus target breakdown** — when a Cerus log has more than one target, a **Damage per target (group total)** expander lists each target and its damage.

Boon colors use the app’s uptime heat ramp; a dash means the player did not have that boon in the selected phase.

---

## Defense

The Defense tab turns EI’s defense fields into a defensive score, rankings, and a mitigation matrix.

### Defensive score

The score is normalized to 100 across the squad and uses these weights:

- **60%** — direct-hit mitigation rate (blocked + evaded + dodged + invulned, as a share of direct hits taken; condition damage is excluded).
- **25%** — fewer downs relative to the squad worst.
- **15%** — fewer deaths relative to the squad worst.

Categories nobody reached are dropped and the remaining weights are rescaled. A player needs at least **10 direct hits taken** to qualify for a hero card. The exact formula is shown as a tooltip on the score.

### What you see

- **Hero cards** — Defensive MVP and two runners-up. Each shows damage taken, hits mitigated, mitigation rate, and downed/death counts.
- **Metric panels** — Damage Taken, Hits Mitigated, Downed, CC Received, and Barrier. Each panel lists the squad ranking and a mini bar; panels with no data are hidden. Downed and CC panels show count plus total time.
- **Down recap** — the top skills by how many players they downed, with deaths and damage.
- **Downs** and **Deaths** feeds — every non-fatal down and every death in time order, with the sources/causes attached.
- **Mitigation matrix** — one row per player, columns for Blocked, Evaded, Dodged, Invuln, Interrupted, Downed, and Dead. Cells are heat-scaled to the column maximum and show each player’s rank in the tooltip.
- **Row expansion** — click a player row to open a detail row with Power, Condition, Strike, Barrier damage taken, hits taken, downs/down time, and deaths.

The **Per 10 min** toggle applies to the damage and barrier values in this tab.

---

## Support

The Support tab summarizes cleanse, breakbar, strip, revive, and stun-break work from EI.

### Support score

The score is normalized to 100 across the squad:

- **35%** — cleanses on allies.
- **30%** — breakbar damage (CC bar damage).
- **20%** — revives.
- **10%** — boon strips.
- **5%** — stun breaks.

Categories nobody produced are dropped and the rest are rescaled to 100. A player needs either breakbar damage or at least two support actions to qualify for a hero card; the hero quote is “Condition Control.”

### What you see

- **Hero cards** — Support MVP and two runners-up, showing cleanses, breakbar damage, revives (with total revive time), and stun breaks.
- **Metric panels** — Cleanses, Breakbar Damage, Boon Strips, Revives, and Stun Breaks, each with squad ranking and a mini bar. Panels with no data are hidden.
- **Boons generated for the group** — every support player with outgoing boon generation, sorted by total uptime points. Each row shows the top boons and their generation percentages; hover a chip for the exact value.
- **Support detail** — a table with rank, player, support score, cleanses, breakbar damage, self-cleanses, boon strips, revives, and stun breaks.

Healing is intentionally not shown: Elite Insights only reports healing when its healing-stats module is enabled, and it is off for these logs.

---

## Summary-only logs

If the log has only a saved Wingman summary, the modal shows:

- A notice that full combat data and the phase/mechanic tabs are unavailable.
- Mode, result, duration, player count, group DPS, and HP left.
- **Top players** — up to 12 rows with class, DPS, damage taken, cleanses, downs, and top boon generation.
- **DPS by phase** — a phase-by-player DPS table when phase data is present.

Use **Try again** to reload. If the log is a dps.report link without a full EI JSON, the same limitation applies.

---

## Cerus

Cerus (including Temple of Febe, which dps.report names that way) is the only encounter with a dedicated Statistics tab and three mechanic drill-downs.

### Statistics

Cerus’s Statistics tab combines squad totals, a fight timeline, and a squad ledger.

#### Stat cards

- **Orb Block Efficiency** — collected orbs divided by collected + leaked, shown as a percentage, with the intercepted/total pair below.
- **Shadows Reached Cerus** — distinct Malicious Shadows that reached Cerus and gained stacks.
- **Empowered Stacks** — total Emp.A stacks gained.
- **Squad Rage Hits** — true Cry of Rage failures.
- **Total Boon Stripped** — summed Envy Wall touches.

When a phase is selected, a phase strip shows squad DPS, cleave, and duration for that phase.

#### Fight Timeline

A single timeline with one lane per mechanic:

- **Orbs blocked** and **Orbs leaked**
- **Close spawn** — malice dropped near Cerus
- **Walk-in** — malice that spawned far away and reached Cerus
- **Cry of Rage** — true dome failure

Each dot is an event or a cluster of events; a badge shows how many events are stacked. Phase bands sit behind the lanes. The efficiency sparkline tracks cumulative orb-block efficiency with a 0–100% axis. Hover a dot for the event time, label, close-spawn player/distance, and running orb/shadow/rage counts.

#### Squad Mechanics

A per-player ledger with **Orbs**, **Cry of Rage**, and **Envy Strips**. Click a column header to sort; the default is orbs descending.

### Shadows

The Shadows tab tracks damage to Malicious Shadows and how the squad contributed to each one.

- Header shows total malice damage across the number of Malicious Shadow targets.
- **Squad overall contribution** lists the top 10 players by damage, with a bar and percentage.
- **Cleave breakdown by phase** expands each phase, showing the number of Malicious Shadows and total phase damage. **Expand All** and **Collapse All** control every phase.
- Each Malicious Shadow expands to its cleave damage and its players. Each player row shows damage and share of that shadow. The **DMG** badge opens a skill breakdown for that player’s damage to that shadow, with skill icons, damage, and percentage.
- The **CC** badge is disabled; CC data for this view is still coming soon.

### Orbs

The Orbs tab tracks Gluttony orbs collected by the squad versus orbs eaten by Cerus.

- Header shows collected / spawned totals and separates leaked (eaten by Cerus) from collected (intercepted).
- **Orbs collected per phase** is a bar chart. Click a phase to expand its per-player collected list and the phase’s collected/leaked totals.
- A leaderboard table lists every player’s total orbs taken.

### Empowered

The Empowered tab explains how Cerus gained Emp.A stacks.

- Header totals for the four stack sources: **Orbs / Shadows / Enraged / Rage**, plus total Empowered stacks gained.
- Each phase shows the phase name, stacks gained in that phase, Cerus’s current stack count, and a source breakdown:
  - **Orbs Absorbed**
  - **Malicious Shadows**
  - **Enraged Smash Slams**
  - **Cry of Rage**
- Each source row has a bar and a stack count.
- **History timeline** expands a chronological feed of the events that built the phase’s stacks, with event labels, details (including close-spawn player/distance), and stack gains.

The same parser/renderer is used by the multi-log Cerus Mechanics view in Analytics.

---

## Harvest Temple — Revealed

The Revealed tab tracks the first **Revealed** proc per phase.

- Columns: Phase, Player, Time, and Source.
- The source identifies how the reveal was detected (Revealed, the player name, or an add name, depending on the parse).
- A disclaimer notes that this is the first player revealed per phase, not necessarily an early break — only the first reveal event recorded is shown.
- If no reveal events were found, the tab shows a “No Revealed breaks detected” message.

---

## Vale Guardian — Teleports

The Teleports tab tracks Unstable Magic Spike teleports from the boss and the split guardians.

- Summary: total teleports, boss teleports, split teleports, and downs after a teleport.
- **Players** — each player’s total teleports, split into boss/split, and their downs.
- **Teleports** — a chronological feed of every teleport, with a `- split` marker for split-guardian teleports.
- **Downs after a teleport** — each down tied to a teleport, with cause and cause detail.

---

## Deimos — Oils

The Oils tab tracks Rapid Decay oils set off by players.

- Summary: total oils triggered, players involved, and downs caused by an oil.
- **Players** — each player’s oil count and downs.
- **Oils** — a chronological feed of every slick trigger, including which players went down by that oil and when. The parser counts the first touch of each slick, not every expansion.

---

## Dhuum CM — Pick Ups

The Pick Ups tab tracks Ender’s Echo holds in Dhuum Challenge Mode. Normal-mode logs do not have Echo pickup events, so this tab is CM-only.

- Summary: total pickups, players who held, and picks that took the player.
- **Total pick ups** — a grid of players with hold counts and a bar, plus how many picks took them.
- **Hold timeline** — one lane per player, with each hold shown as a horizontal segment. Length is time held; red segments mean the Echo took the player. Hover a segment for the exact start/end, duration, and outcome. The axis shows time ticks.
- **Pick Ups** — a chronological feed of every hold, with the held duration and a “taken by the echo” event when the hold ended in a death.

---

## Statues of Darkness — Stun Overrides

The Stun Overrides tab shows CC that was applied to the eyes instead of being left to the light orb’s stun.

- **Filters** — Both eyes, Eye of Judgment, or Eye of Fate.
- Summary shows override counts, players involved, and a split by eye.
- **Players** — per-eye rankings of players who applied Daze, Fear, or Knockdown.
- **Overrides** — a combined chronological feed of CC casts and eye teleports. Each CC entry shows the player, the eye, the CC category icon, the skills used, and the duration. If the cast cannot be matched to a recorded player skill, the feed says so and explains whether it is a familiar/trait/relic or a missing cast at that moment. Teleport entries show the eye name and time.
- Stuns are listed because they are the light orb’s own Flare; they are included so an untimely throw is visible.

---

## Ura — Shards

The Shards tab tracks Bloodstone shard pick-ups and every subsequent drop/use outcome in Normal, CM, and LCM Ura.

- Summary: pickups, drops, bubble saves, picks while saturated, out-of-range picks, wasted picks, early drops, picks lost on a down, late drops, and average float time.
- **Shard pick-ups** — per-player pickup and drop counts.
- **Timeline** — every shard event in time order. Rows show:
  - Picked up the shard.
  - Dropped the shard on a crust target (with a Hardened Crust removal).
  - Dropped the shard in bubbles (with up to four freed players and their float times, plus a “+N more” line).
  - Got downed and dropped the shard.
  - Double pick-up, wasted shard, or a shard scooped by another player.
- Badges/tags mark **saturated**, **out of range**, **wasted**, **early drop**, and **late shard drop**.
- A use that missed its target means the player stood outside the shard’s 180-unit radius.

---

## Aetherblade Hideout CM — Exposed

The Exposed tab tracks Exposed stacks in Aetherblade Hideout Challenge Mode.

- Summary: applications, players affected, and downs.
- **Exposed stacks** — per-player application counts and downs.
- **Timeline** — every Exposed application with the stack count before and after, the attacking skill when it can be tied to a recorded hit, and the source. Downed rows show the player was down while having that many Exposed stacks.

Each Exposed stack raises incoming strike and condition damage by 25% for 60 seconds.

---

## Data limits and troubleshooting

- **Full EI JSON is required** for phase chips, defense/support calculations, and all encounter mechanics. A Wingman summary or a dps.report-only link may fall back to the summary-only view.
- **Cerus Shadows** has no CC data yet; the CC badge is disabled.
- **Support** does not show healing when EI’s healing-stats module is off.
- **Dhuum Pick Ups** and **Aetherblade Exposed** are CM-specific; Normal-mode logs will not have those mechanic fields.
- If a tab shows no data, check that the log is the right encounter/mode and that it has full EI data. Use **Try again** if the modal failed to load.
