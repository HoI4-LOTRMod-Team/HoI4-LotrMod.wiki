# Flags

## Global flags

```
mordor_gondor_war: Gondor and Mordor have at some point been at war
fs_started (global): Fellowship-event has started
fs_nazgul_sent_to_shire: Mordor has tortured Gollum and sent Nazgul to the shire
fs_arrived_in_rivendell: The ring successfully got to Rivendell
fs_fellowship_departed: The fellowship has departe from Rivendell
fs_mirkwood_legolas/tauriel/noone
fs_erebor_gimli/bombur/noone
fs_gondor_boromir/faramir/noone
fs_ring_seized: Some country has seized the ring and the fellowship doesnt exist anymore
fs_lothlorien_invited: Lothlorien has a seat on Elronds council
fs_lothlorien_haldir
fs_lothlorien_orophin
fs_lothlorien_none
fs_elven_fellowship
fs_ring_seized_in_lth
one_ring_upgraded
gandalf_imprisoned
gandalf_saruman_united
saruman_betrayed_sauron
fs_fellowship_breakup (global): If the fellowship has broken up and now its just Sam & Frodo
fs_ring_destroyed (global): set whe ring gets destroyed
fs_arwen_sent (global): Has Rivendell sent Arwen west to help the fellowship?
fs_gandalf_left_fellowship (global): Gandalf has either been killed, plunged into the abyss, or left at Sarn Gebir
gandalf_allowed_into_rohan
gandalf_denied_access_rohan
rohan_has_fallen: Rohan has fallen to the forces of evil
rivendell_has_fallen: Rivendell has fallen to the forces of evil
gondor_has_fallen: Gondor has fallen to the forces of evil
fs_disable_corruption_decision (mordor country flag)
fs_disable_ring_destruction (country flag)
angmar_released_sauron
```
## Country flags

```
FLAGS:
fs_country_notified: Country flag of if this country has received the "fellowship entered our territory" event
fs_early_interception_unlocked: If this country can launch interception attempts BEFORE the fellowship reaches rivendell
fs_has_used_action (country): If this country has either tried to intercept or helped fellowship
fs_neutral_attitude (country): Will likely not intercept nor help
fs_friendly_attitude (country): Will likely help fellowship
fs_hostile_attitude (country): Will likely try to intercept
fs_interceptions_disabled (country): This country is not allowed to launch interception attempts
lth_spider_cooperation
lth_ent_cooperation
whc_white_council_member
```
## Character flags

```
fs_never_send_on_interception (character): AI will not use this character for hunting party
fs_avoid_sending_on_interception (character): AI will avoid using this character for hunting party
fs_strongly_avoid_sending_on_interception (character): AI will strongly avoid using this character for hunting party
```

# Variables and Arrays

```
VARS:
global.fs_currentstate: State the fellowship is currently in
global.fs_steps: How many states the fellowship has advanced in total
global.fs_days_left_in_state: The amount of days the fellowship will still stay in fs_currentstate
global.fs_ring_owner: The country that currently owns the ring
global.ring_mor_attempts_made: The interception attempts mordor has made
global.ring_mor_max_attempts: The maximum interception attempts mordor is allowed to make
character.health: current health of this character
character.isdead: Is this character dead
ROOT.fs_max_casualty_rate: The casualty rate at which an interception will be disengaged
ROOT.ring_bop_casualties: The casualties this country had when the ring_bop_casualties decision was last taken
ROOT.ring_bop_casualties_diff: The casualties this country has taken since the ring_bop_casualties decision was last taken
ROOT.ring_bop_stability
ROOT.ring_bop_stability_diff
ROOT.ring_bop_warsupport
ROOT.ring_bop_warsupport_diff
global.fs_path: The id of the path the fellowship is going
0: prelude
1: cross mountains
2: through moria
3: past Gundabad
4: past Isengard
11/12/13/14: previous + through black gate
21/22/23/24: previous + through minas morgul
(historcial path is 22)

ARRAYS:
global.fs_path_stack: The states that the fellowship will move through in the future
global.fs_eventlog: Localizations of past events that have happened (use GetTokenLocalizedKey)
global.fs_eventlog_prefix_targets: Target scopes correspondings to each entry in the eventlog, which are written at the START of each entry.
global.fs_eventlog_suffix_targets: Target scopes correspondings to each entry in the eventlog, which are written at the END of each entry.
Example: global.fs_eventlog_prefix_targets^0 global.fs_eventlog^0 global.fs_eventlog_suffix_targets^0 == "The Witch King attacks Gandalf"
global.fs_members: Current members of the fellowship
country.fs_hunting_party: The hunting party that will attempt to intercept the ring
```

## Gameplan stuff

```
gameplan_fast_ideology_switch
gameplan_fast_rearm
gameplan_slow_buildup

gameplan_going_unaligned
gameplan_going_cooperative
gameplan_going_revolutionary
gamplan_going_belligerent

gameplan_elven_alliance
```

## Elven-Assembly Stuff

```
FLAGS:
global: ea_elven_alliance_exists

global: ea_vote_in_progress
global: ea_type_hegemony
global: ea_type_martial
global: ea_type_union
global: ea_assembly_in_recess
country: is_elven_alliance_member

global: ea_sanctions_unlocked

global: ea_alliance_advanced_resolutions_unlocked
global: ea_industry_advanced_resolutions_unlocked
global: ea_expansion_advanced_resolutions_unlocked
global: ea_trade_resolutions_unlocked
global: ea_trade_advanced_resolutions_unlocked
global: ea_peace_resolutions_unlocked
global: ea_peace_advanced_resolutions_unlocked
global: ea_research_resolutions_unlocked
global: ea_research_advanced_resolutions_unlocked
global: ea_special_resolutions_unlocked
global: ea_special_advanced_resolutions_unlocked

VARS:
global: ea_current_resolution
global: ea_current_resolution_proposer (country)
country: elven_alliance_proposal_cost

ARRAYS:
global.elven_alliance_members
global.elven_alliance_members_against
global.elven_alliance_members_in_favour
global.elven_alliance_members_abstain
```


## Galadriel's Mirror Stuff

```
m_has_storyline

(ARRAY) mirror_targets_future: Array of countries LTH can look into the future of
(Country flag) mirror_used_as_target: LTH has looked into the past or present of this country

mirror_predicted_gala_edicts_good
mirror_predicted_gala_edicts_bad
mirror_predicted_cele_edicts_good
mirror_predicted_cele_edicts_bad
mirror_predicted_redhorn
mirror_predicted_isengard
mirror_predicted_gundabad
mirror_predicted_vales_accept
mirror_predicted_vales_decline

mirror_has_had_fellowship_vision
mirror_has_had_influence_vision
mirror_has_had_place_vision
mirror_has_had_fall_vision
mirror_has_had_storyline

m_storyline_ritual
m_storyline_ritual_completed
m_storyline_ritual_rune_found
m_storyline_ritual_knows_about_rune
m_storyline_ritual_knows_about_ritual
m_storyline_ritual_chosen_killed
m_storyline_ritual_chosen_buffed
m_storyline_ritual_has_given_name
VAR: m_storyline_ritual_chosen
VAR: m_storyline_ritual_spoken_name1
VAR: m_storyline_ritual_spoken_name2
VAR: m_storyline_ritual_spoken_name3


m_storyline_illness
m_storyline_illness_completed
m_storyline_illness_started
m_storyline_illness_knows_about_illness
m_storyline_illness_knows_about_rift
m_storyline_illness_knows_about_historian

m_storyline_giant
m_storyline_giant_completed
m_storyline_giant_started
m_storyline_giant_knows_about_missing_scouts
m_storyline_giant_knows_about_mound
m_storyline_giant_knows_about_giant
m_storyline_giant_knows_about_researcher
m_storyline_giant_has_failed
m_storyline_giant_arrows
m_storyline_giant_rod

m_storyline_plot
m_storyline_plot_completed
m_storyline_plot_started
m_storyline_plot_knows_about_plot
m_storyline_plot_knows_mirrors_chosen_and_doomed
m_storyline_plot_mystery_man
m_storyline_plot_mystery_man_looked_into_mirror
m_storyline_plot_mystery_man_arrived
m_storyline_plot_mirrors_cult_formed
m_storyline_plot_plot_in_motion
m_storyline_plot_mirrors_doomed_executed
VAR: m_storyline_pot_mirrors_chosen
VAR: m_storyline_pot_mirrors_doomed
```