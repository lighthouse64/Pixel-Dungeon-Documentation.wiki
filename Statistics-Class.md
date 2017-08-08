The Statistics class is the class that has the statistical variables used in the rankings.

# Public Class **Statistics**

**Variables**
***
_Note: this does not include the variables used for key names in the StoreInBundle() and RestoreFromBundle() methods._

```public static int goldCollected``` - Stores the amount of gold the player has collected throughout the game

default value: null

```public static int deepestFloor``` - Stores the deepest level that the player has been to

default value: null

```public static int enemiesSlain``` - Stores the value of how many enemies the player has killed in total

default value: null

```public static int foodEaten``` - Stores the value of how many pieces of food the player has eaten

default value: null

```public static int potionsCooked``` - Stores the value of how many potions the player has cooked in a laboratory

default value: null

```public static int pirahnasKilled``` - Stores the value of how many piranhas the player has killed

default value: null

```public static int nightHunt``` - Stores the value of the total number of enemies the player has killed at night

default value: null

```public static int ankhsUsed``` - Stores the value of how many ankhs the player has used

default value: null

```public static float duration``` - Stores the value of how many turns the player has gone through

default value: null

```public static boolean qualifiedForNoKilling``` - Stores the value of whether or not a level is qualified to give the player the badge for completing a level without killing any enemies

default value: false

```public static boolean completedWithNoKilling``` - Stores the value of whether or not the player will receive the badge for the achievement of completing a level without killing any enemies

default value: false

```public static boolean amuletObtained``` - Stores the value of whether or not the player has the amulet of Yendor

default value: false


**Class Methods**
***

```public static void reset()``` - Sets all numerical public static variables in the statistics class as 0, and sets the qualifiedForNoKilling and amuletObtained variables as false.  This is either to make sure that statistics from a previous game are not carried over, or to Initialize these variables with a value if this is the player's first game.

```public static void StoreInBundle(Bundle bundle)``` - Stores the values of variables in the statistics class into a bundle

Parameters:
* bundle - the bundle that the StoreInBundle() method will use to store data

```public static void RestoreFromBundle(Bundle bundle)``` - Loads data to initialize variable values with from a bundle

Parameters:
* bundle - the bundle that the RestoreFromBundle() method will use to load data from

<br>
<br>
<br>
Parent Folder

https://github.com/lighthouse64/Pixel-Dungeon-Documentation/wiki/Main-Source-Folder-(com.watabou.pixeldungeon)