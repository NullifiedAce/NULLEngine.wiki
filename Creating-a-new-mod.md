# MOD LOADER VERSION

1. In order to create those resource packs we have to the source code of the engine and open it in the Godot Engine. Which can be downloaded either on their [Official Site](https://godotengine.org) or on [Steam](https://store.steampowered.com/app/404790/Godot_Engine/).

2. If you have Godot on your computer  then go to back to the code page on this repo, tap the green button labeled with "Code" and tap "Download ZIP". This will download the source code.

![image](https://github.com/user-attachments/assets/1d1284a3-a42e-4ce0-a2fa-5c11dfe4c46e) 
![image](https://github.com/user-attachments/assets/60d79f93-64b6-4edf-af71-d8aa3446245e)

3. Extract the source code anywhere you like.

_**If you know how to use Godot you can skip to step 8.**_

4. Now open up Godot Engine and you should be greeted with an empty. You should see three buttons on the top. Tap the one called "Import".

![image](https://github.com/user-attachments/assets/bcc3d5dd-2e24-44e1-a154-0f420ec96c74)

5. Now find the folder where you extracted the source code to. Open up the file called "project.godot"

![image](https://github.com/user-attachments/assets/65fe4308-744e-4cf2-9f9e-ba22625d318f)

6. Tap "Import & Edit" to open the project in Godot's Editor.

![image](https://github.com/user-attachments/assets/b7b83fd8-dfaf-405c-8410-fbb35283e27c)

7. Now Godot will take some time to (Re)Import the assets. After Godot (re)imported everything you should be greeted with something like this:

![image](https://github.com/user-attachments/assets/9cc64545-25d9-42a4-84ef-b5f693e760cf)

8. On the left side you'll see the file system. Open the folder called "mod_data" and open the file called "config.tscn".

![image](https://github.com/user-attachments/assets/f401cb8f-3c58-4bf8-8bc1-537ba485d3e4)

9. On the right side you see the inspector. This shows every node data that can be edited. It should look like this. If any categories are closed simply open them by clicking on them.

![image](https://github.com/user-attachments/assets/5ca40cd9-6fe7-4464-b4f9-dd0aaaf40071)

If it doesn't look like this go back to left side and you should see the a tab called "Scene" above the file system. Make sure to have the "config" node selected.

![image](https://github.com/user-attachments/assets/fd78e7d6-1402-4454-b3b8-9827d90d8e12)

10. Now edit the title, description and choose a icon. You can do that with pressing the button next to the default icon. Tap "Load... and find your mod icon.

This will open a file dialog. If you already have a icon placed somewhere in the source code use that, if not add one. I'm sure you know how to add files via the Windows Explorer/MacOS Finder (idk what Linux uses for filesystem).

![image](https://github.com/user-attachments/assets/8bb95d57-aa75-4ec4-ad4a-171b3cd1b90c)

11. You can also set the API and Mod Version. The mod version is well the mod version and the API Version is (I think atleast) the Engine's version this is made with. You can check the version either by running the project and looking in the bottom left corner of the screen or if you prefer open the Project Settings and look for the "Version" string under Application/Config.

![image](https://github.com/user-attachments/assets/8b8ad1b3-d231-4514-a888-561064590dd7)

12. You can also add contributors/credits to the mod config. By default there should be five already. You can either edit them or delete them and add new ones. I won't go into detail with this one as I think it should be simple.

Just click "Add Element" and then a new "Mod Contributor Element appears in the list, click into it and select "New ModContributor" tap on that and it should open. Put everything you need in there.

![image](https://github.com/user-attachments/assets/6fd8f8c1-bfe6-43c7-a8c1-a62af81a5c16)

And that's it you created a mod. It's not yet able to be loaded into NULL Engine but we'll get there!.

---

# SOURCE MODS VERSION

1. In order to create source mods, mods that are built on top NULL Engine's source code and then later build to executables, we have to use the source code of the engine and open it in the Godot Engine. Which can be downloaded either on their [Official Site](https://godotengine.org) or on [Steam](https://store.steampowered.com/app/404790/Godot_Engine/).

2. If you have Godot on your computer then go to back to the code page on this repo, tap the green button labeled with "Code" and tap "Download ZIP". This will download the source code.

![image](https://github.com/user-attachments/assets/1d1284a3-a42e-4ce0-a2fa-5c11dfe4c46e) 
![image](https://github.com/user-attachments/assets/60d79f93-64b6-4edf-af71-d8aa3446245e)

3. Extract the source code anywhere you like.

_**If you know how to use Godot you can skip to step 8.**_

4. Now open up Godot Engine and you should be greeted with an empty. You should see three buttons on the top. Tap the one called "Import".

![image](https://github.com/user-attachments/assets/bcc3d5dd-2e24-44e1-a154-0f420ec96c74)

5. Now find the folder where you extracted the source code to. Open up the file called "project.godot"

![image](https://github.com/user-attachments/assets/65fe4308-744e-4cf2-9f9e-ba22625d318f)

6. Tap "Import & Edit" to open the project in Godot's Editor.

![image](https://github.com/user-attachments/assets/b7b83fd8-dfaf-405c-8410-fbb35283e27c)

7. Now Godot will take some time to (Re)Import the assets. Don't worry for any error alerts, those happen at first opening. After Godot (re)imported everything you should be greeted with something like this:

![image](https://github.com/user-attachments/assets/9cc64545-25d9-42a4-84ef-b5f693e760cf)

8. Now let's change the actual name of the project. Head to the project settings at the top.

![image](https://github.com/user-attachments/assets/7618d166-1772-46bc-a3f7-6dcc3acbdca3)
![image](https://github.com/user-attachments/assets/2f3f0e83-6806-4b5f-8d3e-9cf958983077)

9. Time to change some Settings. But first we should enable "Advanced Settings". This allows us to modify more stuff such as Engine Customization.

![image](https://github.com/user-attachments/assets/939287c7-9b6c-40da-a88a-cd791c2a9e30)

10. Now let's change some stuff:
- Change the name of the Project (Red Outline)
- Change the game version (Yellow Outline)
- Change the save data path (Lime/Green Outline)
- Change the game's icon (Blue Outline)

![image](https://github.com/user-attachments/assets/32067527-0ede-4fff-bb34-d32248d2160e)

11. Next scroll down on the left part until you see "Engine/Customization"

![image](https://github.com/user-attachments/assets/b64881fe-0963-4ea2-9d07-8b8cf2440f59)

Here we can enable/disable some stuff:
- Check for updates: Check if the engine is outdated and prompt the player to update it.
- Chart Editor on release: If the chart editor is allowed to be used in exported builds.
- HUD Editor: Enable/Disable the HUD Editor
- First Launch Menu: Enable/Disable the first launch menu.

![image](https://github.com/user-attachments/assets/7f6b9241-3bdd-4aee-b557-18575a780434)

For working in Godot I recommend disabling "Check For Updates".

Now we're done with creating a mod. It can't be played yet but we will get to that.