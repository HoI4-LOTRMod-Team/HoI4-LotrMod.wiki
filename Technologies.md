Because it's easier, all vanilla techs still exist.
In fact, almost all equipment techs unlock vanilla techs that have been re-named and given a different icon.
As such, it can get slightly confusing when one needs to interact with techs.

## Tech categories

The easiest way to give research bonuses to technologies, is to do so by tech-category.

Example:

```
add_tech_bonus = {
    bonus = 0.5
    uses = 1
    name = "Weapons Bonus"
    category = lotr_infantry_weapons
}
```

will give a boost to any tech in the infantry weapons category on the tree.

A list of all categories is listed below, which are roughly grouped by their tabs in the tech tree:

```
lotr_infantry
lotr_infantry_weapons
lotr_infantry_weapons_sword
lotr_infantry_weapons_spear
lotr_infantry_supportweapons
lotr_infantry_archery
lotr_infantry_archery_bow
lotr_infantry_archery_crossbow
lotr_infantry_specialforces

lotr_support_tech

lotr_cavalry
lotr_cavalry_carriages
lotr_cavalry_archers
lotr_cavalry_light
lotr_cavalry_lancer
lotr_cavalry_heavy

lotr_machines
lotr_machines_ballista
lotr_machines_windlance
lotr_machines_siege_equipment

lotr_knowledge
lotr_knowledge_alchemy
lotr_knowledge_alchemy_herbology
lotr_knowledge_magic
lotr_knowledge_scriptorium
lotr_knowledge_intrigue
lotr_knowledge_intrigue_encryption
lotr_knowledge_intrigue_network
lotr_knowledge_intrigue_decryption

lotr_labour
lotr_labour_metalworking
lotr_labour_metalworking_tools
lotr_labour_metalworking_mining
lotr_labour_construction
lotr_labour_construction_industry
lotr_labour_farming
lotr_labour_farming_leather

lotr_sailing
lotr_sailing_transport
lotr_sailing_longship
lotr_sailing_galley
lotr_sailing_sailingship

lotr_eagles
lotr_fellbeasts

lotr_elven_secrets
lotr_elven_secrets_bow

lotr_dwarven_secrets
lotr_dwarven_secrets_mining
lotr_dwarven_secrets_mithril
lotr_dwarven_secrets_battlewagon

lotr_men_secrets
lotr_men_secrets_rangers
lotr_men_secrets_mumakil

lotr_orcs_secrets
lotr_orcs_secrets_trolls
lotr_orcs_secrets_grond
```

## Technologies

If you are looking to give a research boost or similar to a very specific tech, as opposed to its category, head on into `common/technologies/...` and open the file that corresponds to the tech-tree tab you are looking for.

Most technologies should have fairly intuitive names. If you collapse all code-blocks it should be fairly straight-forward to find what you are looking for.


## Equipment / Units

Unfortunately, many techs, equipment-types and units still retain their vanilla names. They are merely re-named through localization and given a different icon. Sorry about that 😆

Note that, even though the tech names may be vanilla, a lot of the stats / resources and stuff may diverge significantly.

To help with the confusion, here's what each equipment-type translates into:


<body link="#0563C1" vlink="#954F72">



LOTR Unit | Tech | Equipment | Unit | Equipment-Type
-- | -- | -- | -- | --
  |   |   |   |  
Wagons | motorised_infantry | motorized_equipment_1 | motorized | motorized
  |   |   |  |
Archer-Chariots | motorized_rocket_unit | motorized_rocket_equipment_1 | motorized_rocket_brigade | artillery/motorized/rocket
  | motorized_rocket_unit2 | motorized_rocket_equipment_2 |  | 
  |   |   |  
Chariots | mechanised_infantry | mechanized_equipment_1 | mechanised | mechanized
  | mechanised_infantry2 | mechanized_equipment_2 |  |
  | mechanised_infantry3 | mechanized_equipment_3 |  |
  |   |   |  |
Trading Caravan | basic_train | train_equipment_1 |  | train
  | wartime_train | train_equipment_2 |  |
  |   |   |  |
Light Cavalry | gwtank | gw_tank_equipment | light_armor | armor
  | basic_light_tank | light_tank_equipment_1 |  |
  | improved_light_tank | light_tank_equipment_2 |  |
  | advanced_light_tank | light_tank_equipment_3 |  |
  |   |   |  |
Lancers | basic_light_td | light_tank_destroyer_equipment_1 | light_tank_destroyer_brigade | armor/anti_tank
  | improved_light_td | light_tank_destroyer_equipment_2 |  |
  | advanced_light_td | light_tank_destroyer_equipment_3 |  |
  |   |   |  |
Mounted Archers | basic_light_art | light_tank_artillery_equipment_1 | light_sp_artillery_brigade | armor/artillery 
  | improved_light_art | light_tank_artillery_equipment_2 |  |
  | advanced_light_art | light_tank_artillery_equipment_3 |  |
  |   |   |  |
Heavy Cavalry | basic_medium_tank | medium_tank_equipment_1 | medium_armor | armor
  | improved_medium_tank | medium_tank_equipment_2 |  |
  | advanced_medium_tank | medium_tank_equipment_3 |  |
  |   |   |  |
Boar Chariots | boar_chariots | dwarven_mechanized_equipment_1 | mechanised | mechanized
  | boar_chariots2 | dwarven_mechanized_equipment_2 |  |
  |   |   |  |
Scout Eagle | eagle_domestication | scout_plane_equipment_2 | scout_plane | scout_plane
Fighter Eagle | fighter_eagle | fighter_equipment_1 | fighter | fighter
Bomber Eagle | bomber_eagle | strat_bomber_equipment_2 | strat_bomber | strat_bomber
  |   |   |  |
Ballista | interwar_antitank | anti_tank_equipment_1 | anti-tank | anti_tank/infantry
  | antitank2 | anti_tank_equipment_2 |  |
  | antitank5 | anti_tank_equipment_3 |  |
  |   |   |  |
Wind-Lance | interwar_antiair | anti_air_equipment_1 | AA | anti_air/infantry
  | antiair2 | anti_air_equipment_2 |  |
  | antiair5 | anti_air_equipment_3 |  |
  |   |   |  |
Siege-equipment | basic_heavy_tank | heavy_tank_equipment_1 | heavy_armor | armor
  | improved_heavy_tank | heavy_tank_equipment_2 |  |
  | advanced_heavy_tank | heavy_tank_equipment_3 |  |
  |   |   |  |
Siege Tower | super_heavy_tank | super_heavy_tank_equipment_1 | super_heavy_armor | armor
  |   |   |  |
Merchant Ship | convoy_tech | convoy | convoy | convoy
  |   |   |  |
Longship | early_destroyer | destroyer_1 | destroyer | screen_ship
  | basic_destroyer | destroyer_2 |  |
  | improved_destroyer | destroyer_3 |  |
  | advanced_destroyer | destroyer_4 |  |
  |   |   |  |
War Galley | early_light_cruiser | light_cruiser_1 | light_cruiser | screen_ship
  | basic_light_cruiser | light_cruiser_2 |  |
  | improved_light_cruiser | light_cruiser_3 |  |
  | advanced_light_cruiser | light_cruiser_4 |  |
  |   |   |  | |
Sailing Ship | early_heavy_cruiser | heavy_cruiser_1 | heavy_cruiser | capital_ship
  | basic_heavy_cruiser | heavy_cruiser_2 |  |
  | improved_heavy_cruiser | heavy_cruiser_3 |  |
  | advanced_heavy_cruiser | heavy_cruiser_4 |  |
  |   |   |  |
Frigate / Ship of the Line | improved_battleship | battleship_3 | battleship | capital_ship
  | advanced_battleship | battleship_4 |  |
  |   |   |  |
Scout Fellbeast | fellbeast_domestication | scout_plane_equipment_1 | scout_plane | scout_plane
Fighter Fellbeast | fighter_fellbeast | fighter_equipment_0 | fighter | fighter
Bomber Fellbeast | bomber_fellbeast | strat_bomber_equipment_1 | bomber | strategic_bomber
  |   |   |  |
Orc Battering-ram | orc_battering_ram | orc_siege_equipment_1 | heavy_armor | armor
  |   |   |  |
GROND | grond | orc_siege_equipment_2 | grond_battalion | armor
  |   |   |  |
Troll | troll | archetype_troll_equipment | troll_units | armor



</body>

</html>









