Here you can find the basic functionality of the loadout definition. The loadout can have any name as long as it follows the JSON format. Currently two default loadouts exists: `"SoldierLoadout.json"` , `"PoliceLoadout.json"`. Giving AI these, will deploy the defaults from the mod. The files will be available in your default eAI config dir under profile `"profile\eAI\loadout\*"`.

If you define a loadout with a name that does not exist (for example `"MySummerLoadout.json"`), you will find a file with that name under the loadout dir as a template. The AI will be clothed in blue with the loadout shown [[here|https://github.com/mokdevel/eai/wiki/Version-1]].

## Known issues:
- `WeaponMelee` is not implemented yet.
- `BlackList` is not implemented yet.
- In `WeaponRifleMag` and `WeaponHandgunMag` only "any" is currently supported.

## Parameters

The first parameter is the version number of the loadout. You should not edit this yourself.

    "Version": [
        1
    ],

You can define the clothes for AI. If there is just one defined, everyone will get the same item. The item name is a class name defined in DayZ. An (older) reference for class names can be found [[here|https://github.com/CypherMediaGIT/DayZClassNames2020/blob/master/classname2020]] .

    "Shirts": [
        "HikingJacket_Blue"
    ],
    "Pants": [
        "SlacksPants_Blue"
    ],
    "Shoes": [
        "HikingBootsLow_Blue"
    ],
    "BackPacks": [
        "TaloonBag_Blue"
    ],
    "Vests": [
        "PressVest_Blue"
    ],
    "Headgear": [
        "BaseballCap_Blue"
    ],
    "Gloves": [
        "SurgicalGloves_Blue"
    ],

You can add more variety and the selection is done randomly. Example:

    "Shirts": [
        "HikingJacket_Blue",
        "HikingJacket_Green" 
    ],

You can also define blanks as `""` where the AI will not get any of the items. For example, only 25% of AI will get a belt like this:

    "Misc": [
        "", "", "",
        "CivilianBelt"
    ],

A health parameter consist of minimum health and maximum health in percentage. The below defines the clothes to have random health between 10% and 100% (pristine). If you want everything to be pristine, add 100 to both parameters.

    "ClothesHealth": [
        10,
        100
    ],

The weapons are selected in a similar fashion. Having one definition will give the same weapon for everyone. You can define multiple choices and blanks with `""`. Below example will give 10% of AI an melee weapon and a Ruger1022 for everyone.

    "WeaponMelee": [
        "", "", "", "", "", "", "", "", "", 
        "MeleeBat"
    ],
    "WeaponRifle": [
        "Ruger1022"
    ],

A weapon chosen from `WeaponRifle` will get a random amount of magazines from one to three. The magazines are chosen from the compatible magazines defined for the weapon. Currently you can not define the exact mag class names and only "any" is supported.

    "WeaponRifleMag": [
        "any"
    ],
    "WeaponRifleMagCount": [
        1,
        3
    ],

Attachments and optics can be defined. If you use "any" as the class name and the weapon of choice will get one of the compatible optics/attachments. You can define the optics with the exact class name but in case it's not compatible with the weapon, it will not be added. You can use blanks `""` for rarity. 

    "WeaponAttachment": [
        "any"
    ],
    "WeaponOptic": [
        "any"
    ],

As with rifles, you can define the handguns in a similar way. Same logic applies.

    "WeaponHandgun": [
        "MakarovIJ70"
    ],
    "WeaponHandgunMag": [
        "any"
    ],
    "WeaponHandgunMagCount": [
        1,
        3
    ],
    "WeaponHandgunAttachment": [
        "any"
    ],
    "WeaponHandgunOptic": [
        "any"
    ],
    "WeaponHealth": [
        10,
        100
    ],

Attachment health consist of minimum health and maximum health in percentage. The below defines the attachments to have random health between 10% and 100% (pristine). This is valid for both rifles and handguns.

    "AttachmentHealth": [
        10,
        100
    ],

Loot is general items added to every AI inventory. You can add also weapons, specific mags, etc .. generally stuff that you can add to your own inventory. 

    "Loot": [
        "SodaCan_Cola"
    ],

LootRandom is general items added to every AI inventory with a LootRandomChance. This is handy if you want to have some rare loot only found from a fraction of AIs. 

    "LootRandom": [
        "Screwdriver"
    ],
    "LootRandomChance": [
        30
    ],

Loot and LootRandom use the same `LootHealth` parameter.

    "LootHealth": [
        10,
        100
    ],

(TBD - this feature is planned but not implemented yet) `BlackList` is a list of items that you want to ban from AI. For example, if you use `"any"` as the class names, you can deny AIs a specific item (like optic) that you want to have extra rare in your world. Just add those in to the `BlackList`.

    "BlackList": [
        "ReservedForFuture"
    ]