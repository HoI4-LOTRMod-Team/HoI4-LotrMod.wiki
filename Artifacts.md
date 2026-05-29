Artifacts effectively are essentially ideas, except that they have an active effect and show up in a different spot (the artifacts tab).

You can check if a country has an artifact, add an artifact, remove and artifact, swap artifacts etc. just as you would with regular ideas/spirits. Some examples:

```
has_idea = artifact_saurons_mace

add_ideas = artifact_saurons_mace

remove_ideas = artifact_saurons_mace

swap_ideas = {
	remove_idea = artifact_blade_of_oropher
	add_idea = artifact_sarumans_staff
}

# ...
```

## Adding new artifacts (or modifying existing ones)

You will find all the base mod artifacts in `common/ideas/00_lotr_artifacts.txt`.
You can copy an existing one and change it's name (don't forget to change the ID in the on_add and on_remove effects too!).
Otherwise, you can use this template to create a new one:

```
ideas = {

	hidden_ideas = {

		artifact_[insert artifact name] = {
			modifier = {
				# Add your passive modifiers here...
			}

			on_add = {
				add_to_array = { country_artifacts = token:artifact_[insert artifact name] }
				lotr_artifacts_trigger_notification = yes
			}

			on_remove = {
				remove_from_array = { country_artifacts = token:artifact_[insert artifact name] }
			}
		}
	}
}
```

Just as with any other idea, you should give it a name, description and icon. 

With the above, you now have an artifact that has a passive effect. To add an active effect to it, refer to the file `common/scripted_effects/00_lotr_artifacts_effects.txt`.

You can use this same file, or add a scripted effect in any other scripted effect file. The only important part is that the name follow this naming scheme:

```
lotr_artifacts_effects__artifact_[insert artifact name] = {
	add_war_support = 0.03
	# Add your active effects here...
}
```

That's it. You don't need to do anything else!