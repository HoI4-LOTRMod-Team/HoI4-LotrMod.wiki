## Categories

When it comes to advisors, vanilla-hoi4 has forced us to make things rather unintuitive.

There are the following categories:
- Small Council
- Council of Knowledge
- Council of War
- Legistlation

All the slots on the small council and the council of war are slots for *characters*, whilst the rest are slots for *ideas*. The only exception is the theorist from the council of knowledge, who is also a character.

Why is it like this and what is the difference? Well, character-slots benefit from the character system, where one character can have different roles, character flags etc, but cannot have on_add/on_remove effects nor research-bonuses.

## Characters

When it comes to *characters*, the generic ones can be found in `history/general/lotr_generic_advisors.txt`, whilst the non-generic ones are in `history/countries/(...).txt and common/characters/(...).txt`. Generic ones are assigned based on the starting-'race' of the country.

## Ideas

The idea-advisors are located in `common/ideas/zzz_lotr_advisors_[race].txt`
whilst laws are in `common/ideas/00_lotr_laws.txt`.

## Decisions

Some advisors have special interactions with decisions, which can be found in `common/decisions/advisor_decisions.txt`.

## Dynamic modifiers

You may have seen advisors with dynamic modifiers like "grants research speed based on surrender progress" etc. These are (typically) ideas (not characters), which add a dynamic modifier to the country when hired.

These modifiers can be found in `common/dynamic_modifiers/0_dynamic_modifiers_advisors.txt`.

They are updated on a weekly basis through an on_action in `common/on_actions/00_lotr_advisors_on_actions.txt`. This on-action calls a scripted-effect called `lotr_advisors_update_vars_weekly`, which is located in `common/scripted_effects/00_lotr_advisors_scripted_effects.txt`.

# Portraits

There is a custom python-script that automatically generates the small, framed advisor portraits from the regular, large portraits.
It is located in `gfx/leaders/_small_portrait_gen` and produces the contents of a .gfx file as an output. Refer to the readme.txt in that folder.

NOTE: It may require installing some additional dependencies


# Advisor Icons

For your character advisors should have a trait. Whereever that trait is defined, there should be a line "sprite = X"
For idea-advisors, you will have to add a trait with  "sprite = X" (it can be otherwise empty) and give it to them

The X you put in, depends on the slot the advisor takes up:

```
2 : for research advisors
3 : master of ships
4 : architect
5 : army high command
8 : chief researcher
10: treasurer
12: chief advisor
13: political advisor
14: theorist 
15: spymaster
17: master of horses
18: master of war
```