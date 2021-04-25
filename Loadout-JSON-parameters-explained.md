Here you can find the basic functionality of the loadout definition. 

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

A health parameter consist of minimum health and maximum health in percentage. The below defines the clothes to have random health between 10% and 100% (pristine). 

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

A weapon chosen from `WeaponRifle` will get a random amount of magazines from one to three. The magazines are chosen from the compatible magazines defined for the weapon.

    "WeaponRifleMagCount": [
        1,
        3
    ],

Attachments and optics can be defined.

    "WeaponAttachment": [
        "any"
    ],
    "WeaponOptic": [
        "any"
    ],
    "WeaponHandgun": [
        "MakarovIJ70"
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
    "AttachmentHealth": [
        10,
        100
    ],
    "Loot": [
        "SodaCan_Cola"
    ],
    "LootRandom": [
        "Screwdriver"
    ],
    "LootRandomChance": [
        30
    ],
    "LootHealth": [
        10,
        100
    ],
    "BlackList": [
        "ReservedForFuture"
    ]
}
