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
    Item          Quantity    Level     Gender
    APPLE             3       1 - 5     Both
    BAKED POTATO      2       2 - 5     Both
    BEEF              1       1 - 5     Male
    BEETROOT SOUP     1, e -> e.getLevel() > 2));
    BREAD             1       1 - 5     Both
    CAKE              1, e -> e.getLevel() > 3));
    CHICKEN           1       1 - 5     Female
    COOKED BEEF       1, e -> e.getLevel() > 1 && e.isMale()));
    COOKED CHICKEN    1       1 - 5     Female
    COOKED MUTTON     1, e -> e.getLevel() > 1 && !e.isMale()));
    COOKED PORKCHOP   1, e -> e.getLevel() > 1));
    COOKIE            1, e -> e.getLevel() > 3));
    EGG               1, e -> e.getLevel() < 3));
    GOLDEN APPLE      1, e -> e.getLevel() > 3 && !e.isMale()));
    GOLDEN CARROT     1, e -> e.getLevel() > 3 && e.isMale()));
    MILK BUCKET       1, e -> e.getLevel() > 2));
    MUTTON            1       1 - 5     Female
    PORKCHOP          1       1 - 5     Male
    PUMPKIN PIE       1, e -> e.getLevel() > 3));
    SUGAR             1       1 - 5     Both

## RESOURCES
    Item          Quantity    Level     Gender
    COAL              1       1 - 5     Both
    DIAMOND           1, e -> e.getLevel() > 3));
    GOLD ORE          2       1 - 5     Female
    GOLD INGOT        2       1 - 5     Female
    IRON ORE          2       1 - 5     Male
    IRON INGOT        2       1 - 5     Male
    LOG               3       1 - 5     Both
    REDSTONE          5, e -> e.getLevel() > 2));
    WOOL              1       1 - 5     Both

## TOOLS
    Item          Quantity    Level     Gender
    BOOK              1       1 - 5     Female
    BUCKET            1       1 - 5     Both
    PAPER             1, e -> e.getLevel() > 1));
    SHEARS            1       1 - 5     Male
    IRON AXE          1, e -> e.getLevel() > 1));
    IRON HOE          1, e -> e.getLevel() > 1));
    IRON PICKAXE      1, e -> e.getLevel() > 1));
    IRON SHOVEL       1, e -> e.getLevel() > 1));
    DIAMOND AXE       1, e -> e.getLevel() > 3));
    DIAMOND HOE       1, e -> e.getLevel() > 3));
    DIAMOND PICKAXE   1, e -> e.getLevel() > 3));
    DIAMOND SHOVEL    1, e -> e.getLevel() > 3));

## WEAPONS
    Item          Quantity    Level     Gender
    IRON SWORD        1, e -> e.getLevel() > 1));
    DIAMOND SWORD     1, e -> e.getLevel() > 3));

## ARMOR
    Item          Quantity    Level     Gender
    IRON HELMET       1, e -> e.getLevel() > 1));
    IRON CHEST        1, e -> e.getLevel() > 1));
    IRON LEGGINGS     1, e -> e.getLevel() > 1));
    IRON BOOTS        1, e -> e.getLevel() > 1));
    DIAMOND HELMET    1, e -> e.getLevel() > 3));
    DIAMOND CHEST     1, e -> e.getLevel() > 3));
    DIAMOND LEGGINGS  1, e -> e.getLevel() > 3));
    DIAMOND BOOTS     1, e -> e.getLevel() > 3));