# Overview
Inari is a 2D hack-and-slash platformer created as a capstone project by students at Columbia College Chicago. The repo can be found [here.](https://github.com/karenspriggs/INARI) and the game is also playable on [Itch](https://bentocat.itch.io/inari). The game has had four different playable releases, and this goes into my contributions for the fourth release as a gameplay designer. 

## Automatic Quickslot

[![Video][1]][2]

[1]:https://user-images.githubusercontent.com/72125709/221752810-ba9c5920-2f33-44cc-829c-9eb87c5c44eb.png


[2]:https://user-images.githubusercontent.com/72125709/221752997-86c0505c-9f68-46b1-8329-45e452a8a581.mp4

This video shows what happens when the player's inventory is empty and they pick up an item: the item is automatically set to the player's quickslot. Prior to this, there was no quickslot and the player would have to open the inventory and [manually select](https://user-images.githubusercontent.com/72125709/203905429-f3335670-1ff0-4e04-a12b-650718960068.mp4) the item to heal up. This ended up being somewhat detrimental to the game, as players opening up their inventory every time to heal really takes them out of the experience. 

Another option was to just have the items heal the player upon contact, which is how it was for the first release, but I felt that wouldn't work as well since they would be useless if the player found them at full health, or even with 1 HP missing. The quickslot allows players to heal whenever they need or want to by simply pressing a button. If their inventory is empty, the first item they pick up is set automatically to their quickslot, which is much less cumbersome than opening up their inventory to set it manually. This works well since the game currently has only one item, as we have been narrowing down the scope of our game. Ultimately as a capstone project, it won't be lengthy enough to warrant many different inventory items.

## Fire Hazard

[![Video][3]][4]

[3]:https://user-images.githubusercontent.com/72125709/222011525-45a9bc7d-e7ed-4580-a79d-fa6051a6dcab.png


[4]:https://user-images.githubusercontent.com/72125709/222016625-3c5f9c93-3813-48cd-bfce-4912fe98e189.mp4

I felt that the level design of the game was rather limited, since there wasn't a whole lot that could be done besides enemy placements and platforms. I wanted to add a hazard of some sort, and the one that made the most sense was fire. We've decided we don't want the level design to be too punishing for players with things like death pits or hazards that instantly kills the player. The fire fits that, as shown in the video with the player quickly recovering after falling in. It makes sense to have as a hazard as the enemies (which are yōkai) are setting fire to a human village. The fire also puts a higher emphasis on platforming sections, since the entire ground can be made unsafe, which sets it apart from the previous levels where the ground is safe all the way through meaning there was no risk to failing platforming sections.

## Replacing Attack Upgrade to Dash Upgrade

[![Video][5]][6]

[5]:https://user-images.githubusercontent.com/72125709/222022883-c7fd8de4-5951-406f-a64e-6da55198884f.png


[6]:https://user-images.githubusercontent.com/72125709/222023174-fa4aaa17-d9da-4a89-879b-e0ef158177c4.mp4

Originally, the player could choose three stats to upgrade: attack, HP and energy. The goal with the attack upgrade was that player's would be able to upgrade their attack and choose to become a sort of "glass cannon" build, as they would be able to kill enemies faster, but could potentially put themselves at higher risk by not upgrading their HP. However, the attack upgrade ended up conflicting with the combo system of the game, as leveling up attack would directly lead to shorter combos. Shorter combos also lead to the player potentially getting a worse score at the end of the level (ranging from C to S rank), so the attack upgrade ended up causing balancing issues and made the combat feel less satisfying as longer combos couldn't be pulled off.

This meant I had to replace the attack upgrade with something else, and I thought an upgrade to the player's dash made the most sense. The dash is one of the most useful tools in the game, as it can be used both as an attack and as a movement option to get through levels quicker. It only has one weakness, which is that the dash starts with a 1.25 second cooldown before the next dash can be used. Now that it can be upgraded, the player can get it as low as half a second, so they would be able to use it much more often. Unlike the attack upgrade, it also doesn't conflict with anything in the game. 