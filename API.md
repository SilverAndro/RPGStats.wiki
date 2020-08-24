# Getting and setting XP or levels
###### `type` - Component type such as RPGStats.MELEE_COMPONENT
###### `provider` - Component provider (you can get one from a player with `ComponentProvider.fromEntity(serverPlayerEntity)`)
* Add XP and handle leveling up - `RPGStats.addXpAndLevelUp(type, player, addedXP)`
* Get XP - `RPGStats.getComponentXP(type, provider)`
* Set XP - `RPGStats.setComponentXP(type, provider, xp)`
* Get Level - `RPGStats.getComponentLevel(type, provider)`
* Set Level - `RPGStats.setComponentLevel(type, provider, level)`
* Calculate XP to reach level - `RPGStats.calculateXpNeededToReachLevel(level)`

# Events
### Level up
`
LevelUpCallback.EVENT.register((player, type, newLevel) -> {
    System.out.println("Level Up Event");
    System.out.println(player);
    System.out.println(type);
    System.out.println(newLevel);
});
`
### Gain XP
`
GainXPCallback.EVENT.register((player, type, newXP) -> {
    System.out.println("Gain XP Event");
    System.out.println(player);
    System.out.println(type);
    System.out.println(newXP);
});
`

# Adding skills
1. Create a class that implements IStatComponent
2. Register (and save) component type with `public static final ComponentType<YourSkillComponent> SKILL_COMPONENT = RPGStats.registerSkill(new Identifier("modid:statid"), YourSkillComponent.class);`