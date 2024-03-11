Our GFX Search Tool contains sections for effects and triggers: https://hoi4-lotrmod-team.github.io/HoI4-LotrMod/tools/gfx_search/scriptedeffects.html

You can add to this selection by adding a comment with `@docs([Category]): [Description]` above your effect or trigger.

Example:

```
# @docs(Bad Ideas): Declares war on Mordor
# Dev comment: This line doesn't appear in the docs. Only the line above.
declare_war_on_mordor = {
	declare_war_on = MOR
}
```