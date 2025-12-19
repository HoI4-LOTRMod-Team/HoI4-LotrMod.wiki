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
lotr_labour_construction_industry_concentrated
lotr_labour_construction_industry_dispersed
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



| LOTR-Unit         | Unit Name         | Equipment Archetype        | Equipments                   | Tech                    |
|-------------------|-------------------|----------------------------|------------------------------|-------------------------|
|                   |                   |                            |                              |                         |
| Wagons            | motorized         | motorized_equipment        | motorized_equipment_1        | horse_drawn_infantry    |
|                   |                   |                            |                              |                         |
| Archer-Chariots   | archer_chariot    | archer_chariot_chassis     | archer_chariot_chassis_0     | archer_chariot_unit     |
|                   |                   |                            | archer_chariot_chassis_1     | archer_chariot_unit2    |
|                   |                   |                            |                              |                         |
| Chariots          | chariot           | chariot_chassis            | chariot_chassis_0            | chariot_unit            |
|                   |                   |                            | chariot_chassis_1            | chariot_unit2           |
|                   |                   |                            | chariot_chassis_2            | chariot_unit3           |
|                   |                   |                            |                              |                         |
| Trading Caravan   | train             | train_equipment            | train_equipment_1            | basic_train             |
|                   |                   |                            | train_equipment_2            | wartime_train           |
|                   |                   |                            |                              |                         |
| Light Cavalry     | light_cavalry     | light_cavalry_chassis      | light_cavalry_chassis_0      | basic_cav               |
|                   |                   |                            | light_cavalry_chassis_1      | lancer_cav1             |
|                   |                   |                            | light_cavalry_chassis_2      | light_cav3              |
|                   |                   |                            | light_cavalry_chassis_3      | light_cav4              |
|                   |                   |                            |                              |                         |
| Lancers           | lancer_cavalry    | lancer_cavalry_chassis     | lancer_cavalry_chassis_0     | lancer_cav1             |
|                   |                   |                            | lancer_cavalry_chassis_1     | lancer_cav2             |
|                   |                   |                            | lancer_cavalry_chassis_2     | lancer_cav3             |
|                   |                   |                            |                              |                         |
| Mounted Archers   | archer_cavalry    | archer_cavalry_chassis     | archer_cavalry_chassis_0     | archer_cav1             |
|                   |                   |                            | archer_cavalry_chassis_1     | archer_cav2             |
|                   |                   |                            | archer_cavalry_chassis_2     | archer_cav3             |
|                   |                   |                            |                              |                         |
| Heavy Cavalry     | heavy_cavalry     | heavy_cavalry_chassis      | heavy_cavalry_chassis_0      | heavy_cav1              |
|                   |                   |                            | heavy_cavalry_chassis_1      | heavy_cav2              |
|                   |                   |                            | heavy_cavalry_chassis_2      | heavy_cav3              |
|                   |                   |                            | goat_rider_equipment_1       | goat_riders             |
|                   |                   |                            | goat_rider_equipment_2       | goat_riders_2           |
|                   |                   |                            |                              |                         |
| Ballista          | anti_tank_brigade | anti_tank_equipment        | anti_tank_equipment_1        | ballista_0              |
|                   |                   |                            | anti_tank_equipment_2        | ballista_1              |
|                   |                   |                            | anti_tank_equipment_3        | ballista_2              |
|                   |                   |                            |                              |                         |
| Wind-Lance        | anti_air_brigade  | anti_air_equipment         | anti_air_equipment_1         | windlance_0             |
|                   |                   |                            | anti_air_equipment_2         | windlance_1             |
|                   |                   |                            | anti_air_equipment_3         | windlance_2             |
|                   |                   |                            |                              |                         |
| Siege-equipment   | siege_unit        | siege_machine_chassis      | siege_machine_chassis_0      | siege_equipment_0       |
|                   |                   |                            | siege_machine_chassis_1      | siege_equipment_1       |
|                   |                   |                            | siege_machine_chassis_2      | siege_equipment_2       |
|                   |                   |                            |                              |                         |
| Catapult          | catapult          | catapult_chassis           | catapult_chassis_0           | catapult_0              |
|                   | support_catapult  |                            | catapult_chassis_1           | catapult_1              |
|                   |                   |                            |                              |                         |
| Merchant Ship     | convoy            | convoy                     | convoy                       | merchant_ship           |
|                   |                   |                            |                              |                         |
| Longship          | longship          | longship_hull              | longship_hull_0              | longship_0              |
|                   |                   |                            | longship_hull_1              | longship_1              |
|                   |                   |                            | longship_hull_2              | longship_2              |
|                   |                   |                            | longship_hull_3              | longship_3              |
|                   |                   |                            |                              |                         |
| War Galley        | galley            | galley_hull                | galley_hull_0                | war_galley_0            |
|                   |                   |                            | galley_hull_1                | war_galley_1            |
|                   |                   |                            | galley_hull_2                | war_galley_2            |
|                   |                   |                            | galley_hull_3                | war_galley_3            |
|                   |                   |                            |                              |                         |
| Caravel           | caravel           | caravel_hull               | caravel_hull_0               | caravel_0               |
|                   |                   |                            | caravel_hull_1               | caravel_1               |
|                   |                   |                            | caravel_hull_2               | caravel_2               |
|                   |                   |                            | caravel_hull_3               | caravel_3               |
|                   |                   |                            |                              |                         |
| Carrack           | carrack           | carrack_hull               | carrack_hull_0               | carrack_0               |
|                   |                   |                            | carrack_hull_1               | carrack_1               |
|                   |                   |                            |                              |                         |
| Eagles/Fellbeasts | strat_bomber      | archetype_generic_airframe | scout_eagle_airframe         |                         |
|                   |                   |                            | scout_eagle_airframe_0       | eagle_domestication     |
|                   |                   |                            | fighter_eagle_airframe       |                         |
|                   |                   |                            | fighter_eagle_airframe_0     | fighter_eagle           |
|                   |                   |                            | fighter_eagle_airframe_1     | fighter_eagle_2         |
|                   |                   |                            | bomber_eagle_airframe        |                         |
|                   |                   |                            | bomber_eagle_airframe_0      | bomber_eagle            |
|                   |                   |                            | bomber_eagle_airframe_1      | bomber_eagle_2          |
|                   |                   |                            | scout_fellbeast_airframe     |                         |
|                   |                   |                            | scout_fellbeast_airframe_0   | fellbeast_domestication |
|                   |                   |                            | fighter_fellbeast_airframe   |                         |
|                   |                   |                            | fighter_fellbeast_airframe_0 | fighter_fellbeast       |
|                   |                   |                            | fighter_fellbeast_airframe_1 | fighter_fellbeast_2     |
|                   |                   |                            | bomber_fellbeast_airframe    |                         |
|                   |                   |                            | bomber_fellbeast_airframe_0  | bomber_fellbeast        |
|                   |                   |                            | bomber_fellbeast_airframe_1  | bomber_fellbeast_2      |



</body>

</html>









