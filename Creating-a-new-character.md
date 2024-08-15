This page will guide you through the process of creating a new character. I will be using the red imposter sprites from Vs. Impostor V4 to showcase this.

You need three files for creating a new character. Those being:
- The Character's Sprite (.png & .xml)
- The Character's Icon (.png)

With the filesystem open of your choice head to: assets > images > gameplay.
Once there put the icons in the "icons" folder. For the sprites go into the "characters" folder and create a new folder with the characters name. This is not really needed but can clean up the characters folder to not have thousand png and xml files. After creating the folder for your character put the sprites in there. Make sure the file names are the same.

Now go back into Godot's Editor, it'll import the assets into Godot. Once it's done with importing go to the file system tab and open the folder called "Tools". Open up the file called "XML Converter.tscn". This is well a XML Converter that will create a new file that you'll be needing for the animations. Like this nothing will work because you're still using the editor. To use this you'll need to open the game.
With the file open head up to the top right corner and you will see these icons:

![image](https://github.com/user-attachments/assets/dd3a672a-6f7f-45d7-81cc-d7acb521ee07)

Press the fifth button which should be labeled with "Play Current Scene" or simply press "F6". This will now run the game and open the XML Converter directly. This shouldn't take long to open.

Now press the "Choose Sprite" button, this will open a file dialog. Go to assest > images > gameplay > characters > character folder (if you created one) and choose either the ".png" or ".xml" file. Once you have them click open.

There are some options you can change.

- Anim FPS: This is simply the fps every animation will be using
- Looped?: Tick this if all animations should be looped.
- Optimized?: This will not use the same frame as the previous one. This just makes the file size a bit smaller.

If you've setup everything press "Convert". You will see every animation play. This just shows which sprites got converted which by default should be every animation. After the converting is done close the game and go back to the editor. Now in the file system tab head to: scenes > gameplay > characters. These are the character files. Now duplicate the "dad.tscn" file by selecting it and either pressing "CTRL + D" or by right clicking and pressing "Duplicate...". This will open a new window prompting you to rename the file. Name it whatever you want and press "Duplicate". After duplicating it find the file and open it.

This will open the file and you can edit the character. First on the "Scene" tab, which is above the file system tab select the "dad" node and rename it by either pressing "F2" or right clicking on it and pressing "Rename". Put anything there doesn't matter. Now on the left side you'll see the inspector. Open up "General Info" and "Health Icon". There are some stuff you can change in "General Info".
- Is Animated: The option explains themself.
- Can Sing: Pretty self explanatory.
- Sing Duration: This is used for the hold notes (I think so).
- Dance Steps: This is an array for the idle animations. If you're character has an idle animation like GF so, if it has "danceLeft" and "danceRight" put these in here instead of "idle".

Now for the "Health Icon" part. Change the Health Icon the same way you changed the mod icon. By pressing on the arrow next to the icon and choosing "Load...". Go to assets > images > gameplay > icons and choose the icon. If your character's icon has a winning icon or just one icon change the "Health Icon Frame". You can change the "Health Color" too. You can use the pipette to choose the icon color by using the mouse and hovering above the icon above.

![image](https://github.com/user-attachments/assets/6771632d-8353-4f6d-9d99-bc7e1451798e)

Now we can go to the actual character animations. If the daddy dearest sprite isn't fully on screen, hold down the scroll wheel and move the canvas. Now back on the "Scene" Tab select the "AnimatedSprite" node.


