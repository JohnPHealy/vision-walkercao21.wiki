Link to the game:
https://walkercao.itch.io/stalking

Materials used:
https://assetstore.unity.com/packages/2d/textures-materials/stone/stone-cliff-texture-66497
https://assetstore.unity.com/packages/2d/textures-materials/water/stylize-water-texture-153577
https://assetstore.unity.com/packages/3d/handpainted-keys-42044
Sound effects used:
https://www.epidemicsound.com/track/r9RhaI8ImJ/
https://www.epidemicsound.com/track/BPHze4R29S/
https://www.epidemicsound.com/track/RVZEegtsOA/
https://www.youtube.com/watch?v=0XKg_o1YfTg&ab_channel=SoundEffectsFactory
Music used:
https://soundcloud.com/myuu/msp3danger

For my first idea, I will go with a 2d top-down game where the player must reach the end of the level by searching for where to go. to fit the theme of vision the map will be dark and the player will have a flashlight to find their way around the level. for the flashlight, I will try and use raycast and attach it to the player. for the level, I will have it darker and add small dim lights to give the level a better look

the basic idea of the level layout:
![](https://github.com/JohnPHealy/vision-walkercao21/blob/main/Vision%20Game/Images/Screenshot%20(183).png)

ideas of player flashlight:
![](https://github.com/JohnPHealy/vision-walkercao21/blob/main/Vision%20Game/Images/Screenshot%20(182).png)

For the light, I used code that would make it rotate when the player moved their mouse and it was childed to the player object where the movement script would be on.

To make the level dark I removed the directional light and changed the ambient intensity to make it darker. I also changed the background on the main camera to black as well to further lower visibility. once all this was done I added dark stone textures to the walls and floors to give it a better appearance. 

To add a sense of danger I added an enemy ai who will follow the player around the level slowly and kill the player if he hits him. This Ai uses a Nav Mesh to move around the map and avoid walls to reach the player. To add a death screen I created a new scene with the text and in code, I have it to load the new scene when the enemy hits the player. To add more danger I have added toxic pits that had a modified water texture added to them around the map that will kill the player if he steps into it. these pits use the same code as the enemy ai. A particle system was added to the water to give it some green glowing effects

On the level, I have added a wall that will block the players way to a new room. to move it you need to find a pressure plate that will lower the wall out of the way using code. I also added a door the has to be open with a key that would be found around the map. when the player finds the key the player uses the E key to take it and open the door when they are close to it where it will open with an animation. 

I also made the main menu screen with control options so the player can see what the controls are in-game. if the player finds the end of the level I also added an end screen to trigger when they hit a box collider.

Final game layout:
![](https://github.com/JohnPHealy/vision-walkercao21/blob/main/Vision%20Game/Images/Screenshot%20(213).png)