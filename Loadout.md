The loadouts are the AI gear setup including clothes, weapons and loot. You can define 
* a character specific loadouts (eg. sniper) where gear is always the same
* a generic randomized for a whole faction

By default, you can find the loadouts under <profile directory>\eAI\Loadout\ .

For details, see [[Loadout JSON parameters explained]]

## Basics

The order of searching for loadouts before loading:
1) From full path under profile. You can define the path to you mod's loadout files "\mymod\loadout.json"
2) From default eAI config dir under profile "profile\eAI\loadout\*".
3) Copied from the mod (Scripts/Data/Loadout) to "profile\eAI\loadout\*". The name shall match the default loadout names. Currently two default loadouts exists: "SoldierLoadout.json" , "PoliceLoadout.json".
4) Create a dummy loadout (blue clothes) with the given LoadoutFile filename under "profile\eAI\loadout\".

## API

HumanLoadout.Apply(pb_AI, "LoadOut.json");

HumanLoadout.Apply(pb_AI, "$profile:myloadouts/BanditLoadout.json");

## Troubleshooting
### Where to find details of loadout parameters
See [[Loadout JSON parameters explained]]
### AI spawns with blue clothes
This is the default loadout.
### Version mismatch
You may see an error saying that eAI uses newer loadouts than what you have you defined. I will find an updated version with a _fixed, prefix in your loadout directory (SoldierLoadout.json -> SoldierLoadout.json_fixed). In the fixed version, new or added parameters have been added.

## Loadout versions
- [[Version 1]]: Current Loadout version (001)
- [[Version 0]]: Used in Beta release of eAI

