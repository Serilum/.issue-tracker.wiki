<p align="center">
  <b>If you'd like to support what I do, and get a dedicated Minecraft server in the process. Check out BisectHosting!</b>
  <a href="https://www.bisecthosting.com/serilum"><img alt="curseforge" src="https://github.com/ricksouth/serilum-mc-mods/raw/master/description/BisectHosting/promo0.jpg"</a>
</p>

# How to configure mods for Forge
This page exists to help you figure out how to configure mods. Starting from Forge 1.13, the in-game config editor is not available anymore. Config files are still there, but you have to open them from outside the game. The next 14 steps will show you how to find the config files.

It starts with the game opened. Make sure you've installed Forge with the mods you want to configure and launch the game at least once.

The images are from Windows, but it's similar on Mac/Linux. If you need more help feel free to open an [Issue](https://github.com/ricksouth/serilum-mc-mods/issues/new/choose) with a question.



1: There are a few ways to get to your Minecraft instance folder. One way is to click on "Mods" in-game.

![1](https://github.com/ricksouth/serilum-mc-mods/raw/master/description/Wiki/configure_mods/1_Mods_button.png)

2: Then click on "Open mods folder" in the bottom left.

![2](https://github.com/ricksouth/serilum-mc-mods/raw/master/description/Wiki/configure_mods/2_Open_mods_folder.png)

3: You are now in the ./mods folder. Click on .minecraft (or on the name of your instance) at the top.

![3](https://github.com/ricksouth/serilum-mc-mods/raw/master/description/Wiki/configure_mods/3_.minecraft_folder.png)

4: You are now in the main Minecraft instance folder. Double click on **config** to open the config folder.

![4](https://github.com/ricksouth/serilum-mc-mods/raw/master/description/Wiki/configure_mods/4_open_config_folder.png)

5: You are now in the config folder. Here you will find the config files for all mods installed. The config name is derived from the modid, which is usually just the mod name without spaces. In the case of the mod Just Mob Heads, the config file is called **justmobheads-common.toml**. The _common_ suffix means that the config is used for both the server and the client. Some mods might have a different suffix, but the first part is the same.

![5](https://github.com/ricksouth/serilum-mc-mods/raw/master/description/Wiki/configure_mods/5_just_mob_heads_config_file.png)

6: Right-click the config file you want to change. Then click on **Open with**.

![6](https://github.com/ricksouth/serilum-mc-mods/raw/master/description/Wiki/configure_mods/6_open_with_context_menu.png)

7: Click on **More apps v**.

![7](https://github.com/ricksouth/serilum-mc-mods/raw/master/description/Wiki/configure_mods/7_open_with_more_apps.png)

8: Click on **Notepad** or any other text editor you prefer. Click on **Ok**.

![8](https://github.com/ricksouth/serilum-mc-mods/raw/master/description/Wiki/configure_mods/8_open_in_notepad.png)

9: You have now opened the config file as a text document. This file contains all of the config variables a mod author has made available.

![9](https://github.com/ricksouth/serilum-mc-mods/raw/master/description/Wiki/configure_mods/9_just_mob_heads_config_opened.png)

10: In the case of Just Mob Heads, we'll change the **mobSpecificDropChances** line. But you can change whatever you want for your mod of course.

![10](https://github.com/ricksouth/serilum-mc-mods/raw/master/description/Wiki/configure_mods/10_config_line.png)

11: The actual config value is located after the **=**. 

![11](https://github.com/ricksouth/serilum-mc-mods/raw/master/description/Wiki/configure_mods/11_config_line_original_value.png)

12: We'll change it from true to false. After that just save the file, a shortcut is _Ctrl + S_.

![12](https://github.com/ricksouth/serilum-mc-mods/raw/master/description/Wiki/configure_mods/12_config_line_changed_value.png)

13: Relaunch the game.

![13](https://github.com/ricksouth/serilum-mc-mods/raw/master/description/Wiki/configure_mods/13_relaunch_game.png)

14: That's it! You have configured the mod of your choice.

![14](https://github.com/ricksouth/serilum-mc-mods/raw/master/description/Wiki/configure_mods/14_relaunched.png)


Made to assist people having questions about how to configure my mods on CurseForge. For an overview of all Serilum mods you can visit the [profile page](https://www.curseforge.com/members/serilum/projects) or the [overview website](https://minecraft.natamus.com/). Happy modding and thanks for reading!