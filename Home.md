Log on to **snowball.mymc.io** also known as **192.95.10.130:25565** with a 1.11 Minecraft client to play now!

1. [What is Snowball Madness?](#what-is-snowball-madness)
2. [How does Snowball Madness work?](#how-does-snowball-madness-work)
3. [What are multipliers?](#what-are-multipliers)
4. [What are the possible snowball effects?](#what-are-the-possible-snowball-effects)
5. [What is the region protection spell and why do I need it?](#what-is-the-region-protection-spell-and-why-do-i-need-it)
6. [Who created Snowball Madness?](#who-created-snowball-madness)
7. [How can I support Snowball Madness?](#how-can-i-support-snowball-madness)
8. [Where can I get Snowball Madness for my own server?](#where-can-i-get-snowball-madness-for-my-own-server)

## **What is Snowball Madness?**


Snowball Madness is a radical open source plugin for the Minecraft multiplayer server mod Spigot. The plugin works with vanilla clients, and allows for an experience like no other to exist in the world of Minecraft. Snowball Madness can be played PvP, PvE, with groups of friends, or all of the above. You can watch a full demonstration of the plugin [here](https://youtu.be/1yQRn1iMq9w).

## **How does Snowball Madness work?**

You’ll start with a single snowball in your inventory when you spawn in.

<img src="https://github.com/skinnydippingcucumber/simpleplugin/blob/master/snowballhotbar.png?raw=true" width="250">

The basic mechanism consists of using items to create an effect on the snowball where it lands or when you throw it. You can do this by placing an item in the inventory slot directly above the hotbar (1-9) location of the thrown snowball. The snowball refills in your hotbar if there is only one left.

<img src="https://github.com/skinnydippingcucumber/simpleplugin/blob/master/basicmechanic.png?raw=true" width="250">

For example, if you want to create a TNT Explosion, you would place a TNT block in the inventory slot directly above the snowball in the 9th position on your hotbar.

<img src="https://github.com/skinnydippingcucumber/simpleplugin/blob/master/tntexplosions.png?raw=true" width="250">

Then you can throw the snowball in the 9th position on your hotbar to create a TNT Explosion where the thrown snowball lands.

<img src="https://github.com/skinnydippingcucumber/simpleplugin/blob/master/basicmechanic.gif?raw=true" width="250">

## **What are multipliers?**

Multipliers are how you multiply the effects of a snowball. To use multipliers, you place the desired multiplier amount of snowballs in the inventory slots directly above the hotbar (1-9) location of the thrown snowball, leaving the top slot for the item effect.

<img src="https://github.com/skinnydippingcucumber/simpleplugin/blob/master/multiplier2x.png?raw=true" width="250">
<img src="https://github.com/skinnydippingcucumber/simpleplugin/blob/master/multiplier1x.png?raw=true" width="250">

<img src="https://github.com/skinnydippingcucumber/simpleplugin/blob/master/multiplier.gif?raw=true" width="250">

The snowballs will disperse in all directions, with the number of snowballs based on the chosen multiplier amount. The multiplier snowballs and the item in your inventory will not disappear after throwing the snowball in your hotbar (they're infinite!).

## **What are the possible snowball effects?**

These are the known snowball effects:

|Snowball Effect| Item          | Description |
|:-------------:|:-------------:|:-------------:|
| TNT Explosions     |<img src="https://hydra-media.cursecdn.com/minecraft.gamepedia.com/1/1e/TNT.png?version=f24c5f0cbb21f451aa5a22a163e48763" width="50">| Explode TNT when you throw the snowball |
| Fireworks     | <img src="https://hydra-media.cursecdn.com/minecraft.gamepedia.com/3/37/Poppy.png?version=f97df6f7d235913ffcb1ea9ea0b01e1d" width="50">| Ignite a firework where the snowball lands (the color of the flower dictates the color of the firework) |
| Lightning Bolts     | <img src="http://minecraftgaming.ru/wp-content/uploads/2015/10/redstone-torch-e1444218303158.png" width="50">| Bring lightning down where the snowball lands |
| Hyperspeed Horses     | <img src="https://hydra-media.cursecdn.com/minecraft.gamepedia.com/c/ca/Saddle.png" width="50">| Spawn a super fast horse where the snowball lands  |
| Torch Grids    | <img src="http://wiki.terrafirmacraft.com/images/3/3e/TorchOn.png" width="50">| Spawn a torch where the snowball lands  |
| Place Any Block    | <img src="https://hydra-media.cursecdn.com/minecraft.gamepedia.com/7/73/Missing_Texture.png" width="50">| Spawn the chosen block where the snowball lands  |
| Miner's Dream Picks    | <img src="http://www.minecraftopia.com/images/blocks/diamond_pickaxe.png" width="50">| Automatically excavate ores where the snowball lands (the size of the region depends on the pickaxe used)  |
| Ladders and Vines   | <img src="https://hydra-media.cursecdn.com/minecraft.gamepedia.com/6/63/Ladder.png?version=a1380c6aad135f2456ea1eac81dd9733" width="50"><img src="https://hydra-media.cursecdn.com/minecraft.gamepedia.com/b/b2/Vines.png?version=f6d4a094598a8ff650057d7e44396169" width="50">| Automatically spawn ladders or vines on all blocks directly below where the snowball lands|
| Glass Sphere    | <img src="https://hydra-media.cursecdn.com/minecraft.gamepedia.com/8/88/Glass_Bottle.png?version=9530e7b89f55f10f190a69b3ad34db4d" width="50">| Spawn a glass sphere centered where the snowball lands (the radius of the glass sphere depends on the amount of glass bottles in the item stack)  |
| Lazor Arrows    | <img src="https://hydra-media.cursecdn.com/minecraft.gamepedia.com/4/41/Arrow.png?version=cdbf2a253ba53effe6e52e0d78983aeb" width="50">| Fire an arrow when you throw the snowball  |
| Paths    | <img src="http://vignette2.wikia.nocookie.net/minecraft360/images/6/65/WoodenShovel.png/revision/latest?cb=20140922211607" width="50">| Create a grass path where the snowball lands |
| Magnet Snowballs    | <img src="https://hydra-media.cursecdn.com/minecraft.gamepedia.com/0/0a/Iron_Ingot.png" width="50">| Attract mobs to where the snowball lands |
| Jet Packs    | <img src="https://hydra-media.cursecdn.com/minecraft.gamepedia.com/2/25/Firework_Rocket.png?version=4bd17c701677b8598f802fa654fcecb7" width="50">| Fly when you throw the snowball (the trail depends on the firework) |
| Empty Liquids    | <img src="https://hydra-media.cursecdn.com/minecraft.gamepedia.com/5/52/Bucket.png?version=24f9c2781594858da98fb1742d84147a" width="50">| Clear lava and water where the snowball lands |
| Fire    | <img src="https://hydra-media.cursecdn.com/minecraft.gamepedia.com/7/7e/Flint_and_Steel.png?version=4f0997784531cace38645318ff05728b" width="50">| Create fire where the snowball lands |
| Mow Lawns    | <img src="https://hydra-media.cursecdn.com/minecraft.gamepedia.com/d/d1/Shears.png?version=73d0176cbd22ad2de679b4b750874d9f" width="50">| Clear leaves and grass where the snowball lands |
| Grow Trees    | <img src="https://hydra-media.cursecdn.com/minecraft.gamepedia.com/4/43/Oak_Sapling.png?version=7948fd37a780353b10f1ad28061c7c90" width="50">| Grow a tree where the snowball lands (the type of tree depends on the sapling) |
| Baby Animals    | <img src="https://hydra-media.cursecdn.com/minecraft.gamepedia.com/3/3d/Leather.png?version=3a16d8fbb65ac105de8d0d90623cae19" width="50"><img src="https://hydra-media.cursecdn.com/minecraft.gamepedia.com/1/1e/Cooked_Porkchop.png?version=bca5b9cbe160a7b6d0407f7fbffa2751" width="50"><img src="https://hydra-media.cursecdn.com/minecraft.gamepedia.com/2/26/Egg.png?version=8c33a1c7e036cf07ddd84e03c019662a" width="50">| Spawn a baby animal where the snowball lands (the type of animal depends on the drop item) |
| Cooler Animals    | <img src="https://hydra-media.cursecdn.com/minecraft.gamepedia.com/a/a0/String.png?version=43056ddab6249353b2c4fdf14de1123e" width="50"><img src="https://hydra-media.cursecdn.com/minecraft.gamepedia.com/e/e8/Lead.png?version=fdca74fe500ed8f955e345ecb1f95f2e" width="50">| Spawn a pet cat or dog where the snowball lands |
| Hostile Mobs    | <img src="https://hydra-media.cursecdn.com/minecraft.gamepedia.com/f/f6/Rotten_Flesh.png?version=d45e45ecf66e1c9ae76038d1bddfd691" width="50"><img src="https://hydra-media.cursecdn.com/minecraft.gamepedia.com/2/22/Spider_Eye.png?version=08e169db78bded69d105e90481fd8483" width="50"><img src="https://hydra-media.cursecdn.com/minecraft.gamepedia.com/5/5a/Ender_Pearl.png?version=162f0fb99c0f2fbf91847af2830320e8" width="50">| Spawn a hostile mob where the snowball lands (the type of mob depends on the drop item) |
| Minion Armies   | <img src="https://hydra-media.cursecdn.com/minecraft.gamepedia.com/2/2c/Bone.png?version=4c6d6376601a1e5b1e48f5a73e0c0be1" width="50">| Spawn a personal minion where the snowball lands (if your experience level is not strong enough it will attack you!) |
| Horrifying Mobs   | <img src="https://hydra-media.cursecdn.com/minecraft.gamepedia.com/9/9b/Poisonous_Potato.png?version=b42f6bed2e340e1d205cfac6fa7e78b4" width="50">| Spawn a horrifying mob where the snowball lands |
| Advance Time  | <img src="https://hydra-media.cursecdn.com/minecraft.gamepedia.com/3/35/Clock.png?version=817c62af403482e9ed1b86925de88c0b" width="50">| Advance time on the entire server when the snowball lands |

## **What is the region protection spell and why do I need it?**

The server regenerates at the 6 EST daily server reboot! It does this by resetting distinct regions that are 512x512 blocks. If you intend to build persistently you must master the Region Protect spell! Place a diamond block at the center X and Z coordinates (with any Y from bedrock to the 256 height limit) of the region that you want to save and you'll hear a [creepy sound](https://soundcloud.com/user-374357662/regionprotect) if it worked.

<img src="https://hydra-media.cursecdn.com/minecraft.gamepedia.com/4/40/Block_of_Diamond.png?version=b2b77de4a7e26e8a00d336dcc7597f69" width="100"> 

The coordinates (negative and positive, in any combination) for placing diamond blocks to protect regions from regenerating are: 

`256, 768, 1280, 1792, 2304` and so on (the center of regions with edges at `0, 512, 1024, 1536, 2048`). 

To find the nearest block in your region, take the X and Z coordinates and do the following for each coordinate:

1. Divide the number by 512
2. Round to the nearest whole number
3. Multiply by 512
4. Add 256

For example, if you were standing at `(X,Z) = (1234, 5678)` you would do

1. `1234 / 512 = 2.41015625`
2. `2.41015625 ≈ 2`
3. `2 x 512 = 1024`
4. `1024 + 256 = 1280`

and

1. `5678 / 512 = 11.08984375`
2. `11.08984375 ≈ 11`
3. `11 x 512 = 5632`
4. `5632 + 256 = 5888`

Then you would place your diamond block at `(X,Z) = (1280, 5888)` and you'll hear a creepy sound if it worked. It's important to remember that you're placing the diamond block in the center of the region, so you can build 256 blocks in any direction from the diamond block. Anything past that will be reset if it is in a region not marked as persistent in-game.

See to it that your diamond block isn’t destroyed before the 6 EST daily server reboot or else your region will be reset! For that reason, it’s safe to play rough with the Snowball Madness server: damage you do will most likely go away by the next day. Also, by the nature of this game mechanic it’s fine to travel far away from spawn: only regions marked persistent in-game will stay, so explore all you want.


## **Who created Snowball Madness?**

Snowball Madness was created by Chris Johnson (aka Airwindows). A lot of the initial work was done by his brother Dan, who also advocates open source code. You can visit his site [here](http://www.airwindows.com/).

The server plugin was created as an experiment in game balancing: how can you create a wild anarchy land on a Minecraft server and keep it fun and interesting? Airwindows spent a couple-few years tinkering with Snowball Madness. Part of it was thinking up wild things that can be made to happen using ordinary Minecraft clients (only the server is changed), and part of it was about designing the plugin to bear up under the strain of crazy things happening in the world. 

Using the Snowball mechanisms to build up to high level and get lots of stuff is an interesting and novel way to play Minecraft. And making mega-builds in Snowball, perhaps near spawn and perhaps far away, is a great challenge with factors (like horribly powerful mob minions to defend your base from attackers) that just aren’t in the regular game at all! Snowball Madness has managed a lot of things that Minecraft plugin makers find difficult, and the hope is for people to enjoy what’s basically an ‘Airwindows Minecraft plugin’: here’s hoping the same spirit shines through!

## **How can I support Snowball Madness?**

This is all supported through [Patreon](https://www.patreon.com/airwindows), though that’s mostly about plugins. However, when Airwindows does other things, there seems no reason not to also share that, especially when it’s a resource like an open Minecraft server. Maybe Airwindows will see you on Snowball Madness sometime!

## **Where can I get Snowball Madness for my own server?**

Snowball Madness can be downloaded [here](http://www.airwindows.com/wp-content/uploads/2017/03/SnowballMadness.jar_.zip). You can also read the code [here](https://github.com/danieljohnson2/SnowballMadness) on the Github page!