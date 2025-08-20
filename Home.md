Welcome to the Plutonium-T6-Zombies-Hacker-Equipment wiki!

# How to Add Spawn Points for the Hacker Equipment to a Map

If there are no structs populating the array `level.hacker_tool_positions` in GSC after the function `scripts\zm\hacker_main::hacker_location_random_init` is executed, then the script will choose one of the player's initial spawn points and make it the spawn point of the Hacker equipment for the match. This is done through the functions `scripts\zm\hacker_main::hacker_pos` and `scripts\zm\hacker_main::initial_spawn`  
In order to add the Hacker equipment to a map in a location of your choosing, you would preferably do it through a `.d3dbsp` or `.mapents` file that the map uses by pasting the below set of entries into the file and making sure that the model's `"targetname"` field value matches the trigger's `"target"` field value and that this value is unique to this set of entries on this map. You can have multiple spawn points for the game to randomly choose where the Hacker appears from every time it is spawned/traded by having multiple sets of the below entries and using a unique value per set of entries for the trigger's `"target"` and the model's `"targetname"` fields. You are free to modify the `"origin"` and `"angles"` fields' values to those of the position and orientation of your choosing. The console command `viewpos` can be utilised to print your coordinates to the console.
```
{
"classname" "trigger_use"
"origin" "0 0 0"
"radius" "64"
"height" "64"
"targetname" "zombie_equipment_upgrade"
"zombie_equipment_upgrade" "equip_hacker_zm"
"target" "mdl_hacker_1"
}
{
"classname" "script_model"
"origin" "0 0 0"
"angles" "0 0 -90"
"model" "p_zom_moon_hacker_box_closed"
"targetname" "mdl_hacker_1"
}
```
