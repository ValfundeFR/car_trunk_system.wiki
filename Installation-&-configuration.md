**English isn't my primary language. Therefore, it is possible to find some spelling errors, I'm sorry in advance.**
***
### Configuration of the script.

### If you have any problem or question, make a gmodstore ticket or add me on steam ( write a comment before adding me or you'll be denied ).
***
### Moderator menu
Here you have a tool for your moderators, with it, you can clean a trunk, open a trunk no matter the distance and you can also dump a trunk.

> To open the menu, look at a car, take your admin tool and click on the car with it.
* Tool class: `cts_admin-tool`

![](https://i.gyazo.com/1bbdc7c7fdbbbfe1ff41f41ac278368f.gif)
***
### Configuration menu 
As you can see, there is an in-game configuration menu. Therefore, you can edit the script's settings without going into a config file. It's rather simple, huh ;)
#### Type "`cts_config`" in console to open the menu

![](https://i.imgur.com/schsOCP.gif)

Here is some information about the filing of this menu.
## Main configuration:
| Name | Value | Description |
| --- | --- | --- |
| Opening distance | Positive decimal number | Necessary distance between the player and the back of the car to open the trunk |
| Pickup's distance | Positive decimal number | Necessary distance between the player, the entity he wants to pick up and the back of the car to store the entity in the trunk |
| Enable sounds | Boolean | Activate (checked) or not (unchecked) the sounds of the trunk |
| Enable bodygroups | Boolean | Activate (checked) or not (unchecked) the bodygroups of the trunk (working only with available cars)|
| Opening key | Decimal | Set the key you need to press to open the trunk ([available keys](http://wiki.garrysmod.com/page/Enums/IN)) |
| Pickup's key | Decimal | Set the key you need to press to pick up an item and store it in the trunk ([available keys](http://wiki.garrysmod.com/page/Enums/IN)) |
| Use fastDL | Boolean | Activate (checked) or not (unchecked) the fastDL downloads of the sounds |
## Entities whitelist: 
#### How to add an entity to the whitelist:
1. Get the class of the entity you want to add in the whitelist, there are many ways to obtain it
    * Open your spawnlist, find the entity you want to add and make a right click on it and click on "Copy to clipboard"
    * Look at your entity in the game and type in your client console: `lua_run_cl print(LocalPlayer():GetEyeTrace().Entity:GetClass())` **sv_cheats** needs to be activated
1. Type the entity's class in the field "_Entity class_"
1. Type the weight you want to define to the entity in the field "_Weight_"
1. Add the entity by clicking on the "_Add_" button
#### How to remove an entity from the whitelist:
1. Click on the entity you want to remove in the list
1. Click on the "_Remove selected entity_" button
## Vehicles whitelist: 
#### How to add a vehicle to the whitelist:
1. Get the class of the vehicle you want to add in the whitelist, there are many ways to obtain it, I'll give you the simplest one
    * Open your spawnlist, find the entity you want to add and make a right click on it and click on "Copy to clipboard"
1. Type the vehicle's class in the field "_Vehicle class_"
1. Type the space of the vehicle's trunk in the field "_Space_"
1. Add the vehicle by clicking on the "_Add_" button
#### How to remove a vehicle from the whitelist:
1. Click on the vehicle you want to remove in the list
1. Click on the "_Remove selected vehicle_" button

> # Careful, you need to click on the "_Validate_" button to save the changes you made

***
There are only three things you can edit in the config file, this information are not destined to change, that's why they are in the config file.
## Allowed ranks:
- Put in the table "_V.CTS.allowedRanks_" the ranks allowed to open the config menu
```lua
V.CTS.allowedRanks = {
    ["rank"] = true,
    -- example: ["admin"] = true,
}
```
## Allowed players:
- Put in the table "_V.CTS.allowedSteamID_" the steamID of the player allowed to open the config menu
```lua
V.CTS.allowedSteamID = {
    ["steamID32"] = true,
    -- example: ["STEAM_0:0:89803405"] = true,
}
```
## Language:
- Write in the language you want to use among the available languages
```lua
V.CTS.Language = "lang"
-- example: V.CTS.Language = "en"
```