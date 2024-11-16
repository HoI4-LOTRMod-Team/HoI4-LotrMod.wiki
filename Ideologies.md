 
## Ideology groups

There are four "groups", which are the ones that show on the pie-chart:
- belligerent 	(bad guys / fascist)
- cooperative 	(good guys / democratic)
- unaligned		(neutral guys / non-aligned)
- revolutionary	(weird guys / communist)

## Sub-Ideolgoies

Each group has a set of "political stances", which are coded as that groups sub-ideologies (or ideology types).
There are these:

Belligerent:
- supremacist
- domineering
- expansionist

Cooperative:
- protective
- mercantile
- federative

Revolutionary:
- collectivist
- devouring_swarm
- mutinous
- unchained

Unaligned:
- secluded
- isolationist
- survivalist
- defensive
- vigilant
- aloof

If you add/remove any of these, make sure to ammend the following file, so that the localization etc. still work:
in scripted_localisation/subideology_scripted_localization.txt add an entry for their localization and their icon

Our icons are located in gfx\interface\ideologies\subideology_icons and declared in interface/subideology_icons.gfx


### Sub-ideology / Stance switching

Switching from one stance to another is as simple as running (for example) "set_country_leader_ideology = isolationist".

Some stances will switch automatically based on circumstance.
For example, an isolationist power will typically become defensive when attacked, and a domineering power will stop being domineering when puppeted.

These interactions are handled in `events/SubIdeologyEvents.txt`.

Below is a (slightly outdated) graph on our current automatic switches.

![image](https://github.com/Helliaca/HoI4-LotrMod/assets/18307020/a8d6424a-bb8b-4f66-8d8e-8340a86f8c6a)

### Steps required to add new sub-ideology:
- Add it in 00_ideologies.txt
- Add localization in parties_l_english
- Add an icon in gfx\interface\ideologies\subideology_icons
- Declare th icon in interface/subideology_icons.gfx
- Add localization and icon into scripted_localisation/subideology_scripted_localization.txt
- Add any desired auto-changes into events/SubIdeologyEvents.txt

### AI and idealogies:
By adding the following to the effects of a focus tree will the AI know what ideology path they are going down.
`set_country_flag = path_going_unaligned`
_This example will let them know its a unaligned path_<br />
This will let them know for example what advisor to hire. You yourself can also use this for things. You can check it by using the following:
`has_country_flag = path_going_unaligned`