# Files required
You will need your character's *.png and *.xml files, make sure their names match and place them in `assets > images > gameplay > characters`. For better organization you can create a folder for your character.

While not necessarily needed, add the character's icons to `assets > images > gameplay > icons`.
# Making it Godot compatible
Incase you haven't, open up NULL Engine in Godot. Once open head to the `tools` folder and open the `XML Converter.tscn` file in the editor. Your screen should look something like this now:

<img width="640" height="360" alt="image" src="https://github.com/user-attachments/assets/02762bc3-62ec-40da-a8fc-510cf6a88969" />

In the top left corner of Godot you should see seven different buttons next to **Forward+**. Press the one labeled `Run Current Scene` or alternatively press `F6`. This should start the game with the XML Converter menu open.

We first gotta tell Godot what sprites we want to convert, so start by pressing the button labeled **Choose Sprites**. This will open up a file dialog. Head to the folder where you saved your character's *.png and *.xml files, which should be in `assets > images > gameplay > characters`. Choose either the *.png or the *.xml.

Other things you might want to change before we convert these:
* `Anim FPS`: Normally FNF sprites uses 24 FPS for the animations. But if your sprites use a different FPS change it here. This can be changed later on.
* `Looped?`: This should be pretty self explanatory. If checked, all animations will play on loop. This can be changed later on.
* `Optimized?`: Skips duplicate frames, saving up some file space.

Once you're ready, hit **Convert**. You should see all the animations on the right side. A *.res file will be saved in the *.png and *.xml's folder.
# Making use of the *.res file
Head to `scenes > gameplay > characters`, I recommend duplicating the `dad.tscn` file and rename it to something you'd like. Open it and click onto the `AnimatedSprite` node on the left side.

<img width="287" height="111" alt="image" src="https://github.com/user-attachments/assets/4bc36110-c66a-469a-95bb-14b49b20419c" />

Once you've selected it look over to the right side of the editor. Under the `AnimatedSprite2D` category look for the **Sprite Frames** and click on the little arrow facing downards. Press **Load...** and go look for your character's *.res file. For a reminder it should be in this folder: `assets > images > gameplay > characters`.
<img width="353" height="303" alt="image" src="https://github.com/user-attachments/assets/0d02f123-f4d0-4cd5-b4be-67ccdd6972ae" />

Go back to the left side and click onto the `AnimationPlayer` node. This node might be a little complex for Godot beginners so I recommend getting used to it.
