## Effects

```
ROOT sends THIS an event inviting them to their faction
`ROH = { invite_to_faction = yes }`

ROOT sends THIS an event asking to join their faction
`GON = { ask_to_join_faction = yes }`

Add 2-4 civs, mils or dockyards to a random controlled state
`random_state_add_building_slot_and_[civ|mil|doc]_[x2|x3|x4] = yes`

Increase centralization law
`increase_centralization = yes`

ROOT gets an intel bonus on THIS
`MOR = { give_intel_on_country = yes }`

ROOT steals tech bonus from THIS
`MOR = { give_steal_tech_from_country = yes }`

Retires the character, but shows "X dies" as the tooltip
`MOR_sauron = { kill_character = yes }`
```

## Triggers

```
Checks if THIS is the same race as ROOT
`MIR = { is_same_race = yes }`

Checks if THIS is weaker or stronger than ROOT
`GON = { is_weaker = yes }`
`GON = { is_significantly_weaker = yes }`
`GON = { is_stronger = yes }`
`GON = { is_significantly_stronger = yes }`

Checks it the AI of THIS has the same / a different gameplan as the AI of root
`ERE = { is_going_same_path_as_root = yes }`
`ERE = { is_going_different_path_as_root = yes }`
```