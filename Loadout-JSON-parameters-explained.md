Here you can find the basic functionality of the loadout definition. 

    `"Version": [`
        `1`
    `],`

The version number of the loadout. You should not edit this yourself.

    `"Shirts": [`
        `"HikingJacket_Blue"`
    `],`
    `"Pants": [`
        `"SlacksPants_Blue"`
    `],`
    `"Shoes": [`
        `"HikingBootsLow_Blue"`
    `],`
    `"BackPacks": [`
        `"TaloonBag_Blue"`
    `],`
    `"Vests": [`
        `"PressVest_Blue"`
    `],`
    `"Headgear": [`
        `"BaseballCap_Blue"`
    `],`
    `"Gloves": [`
        `"SurgicalGloves_Blue"`
    `],`

The clothes for the AI. If there is just one defined, everyone will get the same item. You can add more variety and the selection is done randomly.

Example:

    `"Shirts": [`
        `"HikingJacket_Blue",`
        `"HikingJacket_Green"` 
    `],`

You can also define blanks where the AI will not get any of the items. For example, only 25% of AI will get a belt like this:

    `"Misc": [`
        `"", "", "",`
        `"CivilianBelt"`
    `],`



    `"ClothesHealth": [`
        `10,`
        `100`
    `],`
    `"WeaponMelee": [`
        `"MeleeBat"`
    `],`
    `"WeaponRifle": [`
        `"Ruger1022"`
    `],`
    `"WeaponRifleMagCount": [`
        `1,`
        `3`
    `],`
    `"WeaponAttachment": [`
        `"any"`
    `],`
    `"WeaponOptic": [`
        `"any"`
    `],`
    `"WeaponHandgun": [`
        `"MakarovIJ70"`
    `],`
    `"WeaponHandgunMagCount": [`
        `1,`
        `3`
    `],`
    `"WeaponHandgunAttachment": [`
        `"any"`
    `],`
    `"WeaponHandgunOptic": [`
        `"any"`
    `],`
    `"WeaponHealth": [`
        `10,`
        `100`
    `],`
    `"AttachmentHealth": [`
        `10,`
        `100`
    `],`
    `"Loot": [`
        `"SodaCan_Cola"`
    `],`
    `"LootRandom": [`
        `"Screwdriver"`
    `],`
    `"LootRandomChance": [`
        `30`
    `],`
    `"LootHealth": [`
        `10,`
        `100`
    `],`
    `"BlackList": [`
        `"ReservedForFuture"`
    `]`
`}`