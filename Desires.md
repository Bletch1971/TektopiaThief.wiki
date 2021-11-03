# The Desired of a Thief
When a thief enters your village they chose a desired item from the list below. The desired item is completely random, but does have a few rules that govern what the thief has access to. These rules include 
1. The level of the thief - less experienced thieves will take lesser value items, and more experienced thieves will take the higher value items.
2. The gender of the thief - each gender does have a few specific items they prefer.

The Number of villagers in your village will determine the level of the thief.
* 0-19 - level 1
* 20-29 - level 2
* 30-39 - level 3
* 40-49 - level 4
* 50+ - level 5
***

Here is a list of the desires that the Thief has.

## CROPS
    Item          Quantity    Level     Gender
    BEETROOT          5       1 - 5     Male
    CARROT            5       1 - 5     Female
    POTATO            5       1 - 5     Both
    WHEAT             5       1 - 2     Both

## FOOD
    APPLE, 3, null));
    BAKED_POTATO, 2, e -> e.getLevel() > 1));
    BEEF, 1, e -> e.isMale()));
    BEETROOT_SOUP, 1, e -> e.getLevel() > 2));
    BREAD, 1, null));
    CAKE, 1, e -> e.getLevel() > 3));
    CHICKEN, 1, e -> !e.isMale()));
    COOKED_BEEF, 1, e -> e.getLevel() > 1 && e.isMale()));
    COOKED_CHICKEN, 1, e -> !e.isMale()));
    COOKED_MUTTON, 1, e -> e.getLevel() > 1 && !e.isMale()));
    COOKED_PORKCHOP, 1, e -> e.getLevel() > 1));
    COOKIE, 1, e -> e.getLevel() > 3));
    EGG, 1, e -> e.getLevel() < 3));
    GOLDEN_APPLE, 1, e -> e.getLevel() > 3 && !e.isMale()));
    GOLDEN_CARROT, 1, e -> e.getLevel() > 3 && e.isMale()));
    MILK_BUCKET, 1, e -> e.getLevel() > 2));
    MUTTON, 1, e -> !e.isMale()));
    PORKCHOP, 1, e -> e.isMale()));
    PUMPKIN_PIE, 1, e -> e.getLevel() > 3));
    SUGAR, 1, null));

## RESOURCES
    COAL, 1, null));
    DIAMOND, 1, e -> e.getLevel() > 3));
    GOLD_ORE, 2, e -> !e.isMale()));
    GOLD_INGOT, 2, e -> !e.isMale()));
    IRON_ORE, 2, e -> e.isMale()));
    IRON_INGOT, 2, e -> e.isMale()));
    LOG, 3, null));
    REDSTONE, 5, e -> e.getLevel() > 2));
    WOOL, 1, null));

## TOOLS
    BOOK, 1, e -> !e.isMale()));
    BUCKET, 1, null));
    PAPER, 1, e -> e.getLevel() > 1));
    SHEARS, 1, e -> e.isMale()));
    IRON_AXE, 1, e -> e.getLevel() > 1));
    IRON_HOE, 1, e -> e.getLevel() > 1));
    IRON_PICKAXE, 1, e -> e.getLevel() > 1));
    IRON_SHOVEL, 1, e -> e.getLevel() > 1));
    DIAMOND_AXE, 1, e -> e.getLevel() > 3));
    DIAMOND_HOE, 1, e -> e.getLevel() > 3));
    DIAMOND_PICKAXE, 1, e -> e.getLevel() > 3));
    DIAMOND_SHOVEL, 1, e -> e.getLevel() > 3));

## WEAPONS
    IRON_SWORD, 1, e -> e.getLevel() > 1));
    DIAMOND_SWORD, 1, e -> e.getLevel() > 3));

## ARMOR
    IRON_HELMET, 1, e -> e.getLevel() > 1));
    IRON_CHESTPLATE, 1, e -> e.getLevel() > 1));
    IRON_LEGGINGS, 1, e -> e.getLevel() > 1));
    IRON_BOOTS, 1, e -> e.getLevel() > 1));
    DIAMOND_HELMET, 1, e -> e.getLevel() > 3));
    DIAMOND_CHESTPLATE, 1, e -> e.getLevel() > 3));
    DIAMOND_LEGGINGS, 1, e -> e.getLevel() > 3));
    DIAMOND_BOOTS, 1, e -> e.getLevel() > 3));