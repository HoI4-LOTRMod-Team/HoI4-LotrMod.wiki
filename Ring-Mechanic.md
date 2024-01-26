## Events and Triggers

The vast majority of stuff concerning the ring mechanic takes is in `common/scripted_effects/ring_scripted_effects.txt`, `common/scripted_effects/ring_scripted_effects.txt` and `common/scripted_triggers/ring_scripted_triggers.txt`

There's a scripted effect known as `ring_daily_update`, which runs daily through an on_update. The scope of this effect is the Northern Wastes (lol).
All it really does, is check and decrease the `global.fs_days_left_in_state` variable. If it reaches zero, `execute_fellowship_step` is executed.

The execute step effect (located at the top of `ring_scripted_effects.txt`) is where most of the magic happens. This effect will check which state the fellowship enters and run custom events, like encounters etc.

## Characters

The fellowship is effectively just an array of hoi4 characters. You can add pretty much *any* character to the fellowship, from Galadriel to the Witch King. You can do so like this:

`MOR_Witch_King = { ring_add_member_to_fellowship = yes }`

*However*, their portrait will NOT work this way. The portrait GFX needs to be defined as `GFX_fs_member_[Character Name here]`.

All characters currently used for fellowship purposes, are in the `common/characters/_fellowship.txt` file. Instead of adding any ol' chaps into the array, I suggest defining them here first.

Since characters need to be recruited by a country in order to exist, all the fellowship characters are (secretly) recruited by the Shire.
Likewise, many scripted effects etc. run with the Shire as their scope. Example:

```
SHI = { FS_frodo = { ring_add_member_to_fellowship = yes } }
```

Typically, scripted effects should have a code comment stating what scope it expects.

### Stats

Each character should be a "corps_commander", where each of the stats reflects some custom attribute:
- attack_skill:		The damage this character does in combat
- defense_skill:	The amount of damage this character can take before dying
- planning_skill:	'Stealth skill'. (For defenders/fellowship: increases chance at not being detected/avoiding combat) (For attackers: Chance at finding/locating the fellowship during an interception attempt)
- logistics_skill:	'Dexterity skill'. Chance at dodging avoiding/attacks

## Eventlog

Any ring-related events will typically add a line into the 'eventlog'.

In code, the eventlog consists of three separate arrays. One for prefix targets, one for the core message and one for suffix messages.
Here is an example of what this translates into:

MESSAGE: "Boromir attacks Frodo"
FS_boromir is the prefix target
" attacks " is the message
FS_frodo is the suffix target.

The localization will simply call `X.GetName` on the prefix and suffix targets. As such, you can have states, countries, leaders etc. all as targets.

### Defining new messages/entries

If you want add a new type of message for the eventlog, for example "[character] helps out [other_character]" you will first have to define the " helps out " string.

You do this by going into `common/script_enums.txt`, scroll to the bottom and in the long list of `script_enum_ringevent_localiaztion_key`, add an entry like `fs_event_helps_out`. 

Then simply define a localization for it:

```
fs_event_helps_out:0 " helps out "
```

If you want to know how to add an entry of this type to the eventlog, read the next section.

### Adding a new entry

Adding a new line/entry to the eventlog consists of four steps, all of which *HAVE* to be done, or else the eventlog breaks.

Here's how it looks like in code:

```
add_to_array = { global.fs_eventlog_prefix_targets = MOR }
add_to_array = { global.fs_eventlog_suffix_targets = 0 }
add_to_array = { global.fs_eventlog = token:fs_event_takes_the_ring }
ring_trim_eventlog = yes
```

This example adds a message of "Mordor takes the ring". This is what each line does:
- The first line, adds Mordor as the prefix target. 
- The second line adds a 0 as the suffix (this message doesn't have/need one. Even if not required, you need to add *something* to the array. A 0 will do)
- The thirds line defines the message. In this case " takes the ring."
- The final line makes sure the eventlog has a maximum length of 25. The eventlog is displayed through a recursive, scripted localization (`DisplayRingEventLog`). The limit on recursion depth is quite low, so remember calling this, or you will get faulty stuff in the log.

For specific/custom events, the prefix and suffix targets will likely both be 0.
Whether they are 0 or not, make sure to have all four lines of code. Otherwise you risk screwing up the eventlog entirely :O

### Corruption system
There are 5 stages of corruption and all of those stages have a linked hidden national spirit for applying the effects. Those can be found in `common/ideas/ring_corruption.txt`. The corruption can go up or down by using the following scripted effects ring_corruption_percentage_down[_20] or ring_corruption_percentage_up[_20]. This and the logic of switching between the hidden national spirits can be found in `command/scripted_effects/ring_scripted_effects_common.txt`. 
The effects that you can see in the decisions tab are custom variables that are set every time you switch when the on_add of the national spirit is run.