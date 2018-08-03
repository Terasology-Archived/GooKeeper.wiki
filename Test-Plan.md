# Test Plan

## Fetching the module
- For testing the module, firstly you need to clone it into your project workspace via groovy using `./groovyw module get GooKeeper` (can differ based on the environment). You may as well use the command `./gradlew fetchModuleGooKeeper`. <br>
With the new module fetched, you need to regenerate the IntelliJ project file by using the command `./gradlew idea`(again, can differ based on the environment)

## New game setup
- Launch the game and create a new game under "Single Player" mode.
- In the `Gameplay Template` option, select `GooKeeper`.
- Under `Advanced` game settings, select the `GooKeeper` module from the list and activate it. This will activate the required dependencies as well.

## Playthrough
Here's a short video demonstrating gooey capturing, visitor system and other equipment.
[Video link](https://www.youtube.com/watch?v=auDelZQlAnU)

## Player Inventory
So initially the player starts with all the basic requirements, such as the PlazMaster cannon, Slime-pod launcher, pen blocks, visit blocks, visitor entrance block details of which can be found displayed on the HUD. <br>
<!--
In order to spawn the GooZoo structure, 
1. Activate the "toolbox" item and select "StructureTemplates" from the list of options.
2. Under this option, select the "GooKeeper:GooZoo" option. This will give you a `StructureTemplate` item in your inventory. 
3. Select this item and activate it while pointing at any of the ground blocks. 
<p> This will instantiate your brand new GooZoo and now you are ready to go Gooey hunting!
-->
In order to build your own GooZoo, you are provided with gooey pen blocks of 3 types - namely Red, Blue and Yellow. You can create pens for the gooeys that you would be capturing using these blocks. A typical pen looks like the following , although you are free to design pens of your liking, but make sure that they are "closed" so that the captured gooeys dont sneak their way out! <br> <br> 
<p align="center">
  <img src="https://github.com/Terasology/GooKeeper/blob/breeding-system/screenshots/Terasology-180803011519-1152x720.jpg" width="480" title="hover text">
</p>

## Gooey Capturing
You are provided with the revolutionary <b>PlazMaster 3000</b> cannon which can be used to stun gooeys! In order to use the gun, just aim towards any gooey and press <b>Right Mouse-Click</b>. <br>
Beware! They will get hurt and may come chasing you but you must keep firing your shots and ultimately stun them. <br> <br>
When a gooey gets stunned, this is the time to select your <b>Slime Pod Launcher</b> and activate it by pressing <b>Right Mouse-Click</b> to throw out a slime pod to capture it and if you are lucky, you might successfully capture it! <br> <br>
With the gooey captured, pick up the thrown slime pod and bring it back to your zoo. In order to release the captured gooey, make sure to select the slime pod item and then while aiming at the ground blocks within any pen corresponding to the captured gooey type**, press <b>Right Mouse-Click</b>. This will release the captured gooey, and congratulations you have successfully completed your first gooey hunt! <br> 

## Gooey Feeding
Once you have captured a gooey, its going to be nurtured and nourished - just like a baby! You can point towards one of your captured gooeys, which would reveal a tooltip displaying the gooeys current health status, as well as the items that can be fed to it. <br> <br>
Grab any of the food item blocks and keep it held. In order to feed the gooey, you need to <b>"activate"</b> it by pointing towards it and pressing <b>E</b>. This would bring up a screen wherein you can choose whether to feed the gooey, or make it follow you, and of course you choose the former here. This way, you need to take care of all your captured gooeys, or else ...

## Gooey Follow
One interesting mechanic is that you can take your gooeys for a walk! All you need is one food item that they absolutely love and then just lure them with it. In order to do this, you need to "activate" the gooey entity by pressing <b>E</b> whilst keeping the food item block held. This will make a screen pop up wherein you can select to <b>"Lure"</b> the gooey, and then it will start following you! You can enjoy this mechanic in several ways - to take a casual stroll around the GooWorld, or lead it towards the breeding station and generate new gooey varieties!