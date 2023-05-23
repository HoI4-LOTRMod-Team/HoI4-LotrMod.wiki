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

All technologies should have fairly intuitive names. If you collapse all code-blocks it should be fairly straight-forward to find what you are looking for.


## Equipment / Units

Unlike techs, many equipment-types and units still retain their vanilla names. They are merely re-named through localization and given a different icon. Sorry about that 😆

Note that, even though the tech names may be vanilla, a lot of the stats / resources and stuff may diverge significantly.

To help with the confusion, here's what each equipment-type translates into:


<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/kahl/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/kahl/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\,";
	mso-displayed-thousand-separator:"\.";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
-->
</style>
</head>

<body link="#0563C1" vlink="#954F72">



LOTR Unit | Tech | Equipment | Unit
-- | -- | -- | --
  |   |   |  
Wagons | motorised_infantry | motorized_equipment_1 | motorized
  |   |   |  
Archer-Chariots | motorized_rocket_unit | motorized_rocket_equipment_1 | motorized_rocket_brigade
  | motorized_rocket_unit2 | motorized_rocket_equipment_2 |  
  |   |   |  
Chariots | mechanised_infantry | mechanized_equipment_1 | mechanised
  | mechanised_infantry2 | mechanized_equipment_2 |  
  | mechanised_infantry3 | mechanized_equipment_3 |  
  |   |   |  
Trading Caravan | basic_train | train_equipment_1 |  
  | wartime_train | train_equipment_2 |  
  |   |   |  
Light Cavalry | gwtank | gw_tank_equipment | light_armor
  | basic_light_tank | light_tank_equipment_1 |  
  | improved_light_tank | light_tank_equipment_2 |  
  | advanced_light_tank | light_tank_equipment_3 |  
  |   |   |  
Lancers | basic_light_td | light_tank_destroyer_equipment_1 | light_tank_destroyer_brigade
  | improved_light_td | light_tank_destroyer_equipment_2 |  
  | advanced_light_td | light_tank_destroyer_equipment_3 |  
  |   |   |  
Mounted Archers | basic_light_art | light_tank_artillery_equipment_1 | light_sp_artillery_brigade
  | improved_light_art | light_tank_artillery_equipment_2 |  
  | advanced_light_art | light_tank_artillery_equipment_3 |  
  |   |   |  
Heavy Cavalry | basic_medium_tank | medium_tank_equipment_1 | medium_armor
  | improved_medium_tank | medium_tank_equipment_2 |  
  | advanced_medium_tank | medium_tank_equipment_3 |  
  |   |   |  
Boar Chariots | boar_chariots | dwarven_mechanized_equipment_1 | mechanised
  | boar_chariots2 | dwarven_mechanized_equipment_2 |  
  |   |   |  
Scout Eagle | eagle_domestication | scout_plane_equipment_2 | scout_plane
Fighter Eagle | fighter_eagle | fighter_equipment_1 | fighter
Bomber Eagle | bomber_eagle | strat_bomber_equipment_2 | strat_bomber
  |   |   |  
Ballista | interwar_antitank | anti_tank_equipment_1 | anti-tank
  | antitank2 | anti_tank_equipment_2 |  
  | antitank5 | anti_tank_equipment_3 |  
  |   |   |  
Wind-Lance | interwar_antiair | anti_air_equipment_1 | AA
  | antiair2 | anti_air_equipment_2 |  
  | antiair5 | anti_air_equipment_3 |  
  |   |   |  
Siege-equipment | basic_heavy_tank | heavy_tank_equipment_1 | heavy_armor
  | improved_heavy_tank | heavy_tank_equipment_2 |  
  | advanced_heavy_tank | heavy_tank_equipment_3 |  
  |   |   |  
Siege Tower | super_heavy_tank | super_heavy_tank_equipment_1 | super_heavy_armor
  |   |   |  
Merchant Ship | convoy_tech | convoy | convoy
  |   |   |  
Longship | early_destroyer | destroyer_1 | destroyer
  | basic_destroyer | destroyer_2 |  
  | improved_destroyer | destroyer_3 |  
  | advanced_destroyer | destroyer_4 |  
  |   |   |  
War Galley | early_light_cruiser | light_cruiser_1 | light_cruiser
  | basic_light_cruiser | light_cruiser_2 |  
  | improved_light_cruiser | light_cruiser_3 |  
  | advanced_light_cruiser | light_cruiser_4 |  
  |   |   |  
Sailing Ship | early_heavy_cruiser | heavy_cruiser_1 | heavy_cruiser
  | basic_heavy_cruiser | heavy_cruiser_2 |  
  | improved_heavy_cruiser | heavy_cruiser_3 |  
  | advanced_heavy_cruiser | heavy_cruiser_4 |  
  |   |   |  
Frigate / Ship of the Line | improved_battleship | battleship_3 | battleship
  | advanced_battleship | battleship_4 |  
  |   |   |  
Scout Fellbeast | fellbeast_domestication | scout_plane_equipment_1 | scout_plane
Fighter Fellbeast | fighter_fellbeast | fighter_equipment_0 | fighter
Bomber Fellbeast | bomber_fellbeast | strat_bomber_equipment_1 | bomber
  |   |   |  
Orc Battering-ram | orc_battering_ram | orc_siege_equipment_1 | heavy_armor
  |   |   |  
GROND | grond | orc_siege_equipment_2 | grond_battalion



</body>

</html>









