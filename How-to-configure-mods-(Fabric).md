<p align="center">
  <b>If you'd like to support what I do, and get a dedicated Minecraft server in the process. Check out BisectHosting!</b>
  <a href="https://www.bisecthosting.com/serilum"><img alt="curseforge" src="https://github.com/ricksouth/serilum-mc-mods/raw/master/description/BisectHosting/promo0.jpg"</a>
</p>

# How to configure mods for Fabric
This page exists to help you figure out how to configure mods. The next 15 steps will show you how to find and edit the config files.

It starts with the game opened. Make sure you've installed Fabric with the mods you want to configure and launch the game at least once.

The images are from Windows, but it's similar on Mac/Linux. If you need more help feel free to open an [Issue](https://github.com/ricksouth/serilum-mc-mods/issues/new/choose) with a question.

.


1: There are a few ways to get to the config folder. One way is from the in-game main menu. Click on **Options** at the bottom.

![1](https://github.com/ricksouth/serilum-mc-mods/raw/master/description/Wiki/configure_mods_fabric/1_open_game_options.png)

2: You're now in the options screen. Click on **Resource Packs**.

![2](https://github.com/ricksouth/serilum-mc-mods/raw/master/description/Wiki/configure_mods_fabric/2_open_resource_packs.png)

3: Lastly click on the **Open Pack Folder**. This takes you to your minecraft instance folder.

![3](https://github.com/ricksouth/serilum-mc-mods/raw/master/description/Wiki/configure_mods_fabric/3_open_pack_folder.png)

4: Click on .minecraft (or your instance name) at the top. This takes you to the root minecraft folder.

![4](https://github.com/ricksouth/serilum-mc-mods/raw/master/description/Wiki/configure_mods_fabric/4_minecraft_folder.png)

5: From here double click on the **config** folder.

![5](https://github.com/ricksouth/serilum-mc-mods/raw/master/description/Wiki/configure_mods_fabric/5_double_click_config.png)

6: This folder contains the configuration files for the mods you've installed. Some have the **.json** file extension and some have **.json5**. These are pretty much the same. You can open them with a text editor.

![6](https://github.com/ricksouth/serilum-mc-mods/raw/master/description/Wiki/configure_mods_fabric/6_replanting_crops_config_select.png)

7: You might have already set the default editor for json files. If not, you can right-click the file you want to edit. We're going to edit the config file for Replanting Crops, called replantingcrops-fabric.json. After right-clicking the file, click on **Open with**.

![7](https://github.com/ricksouth/serilum-mc-mods/raw/master/description/Wiki/configure_mods_fabric/7_open_with.png)

8: We're looking for Notepad (or choose your own text editor). Click on **More apps v**.

![8](https://github.com/ricksouth/serilum-mc-mods/raw/master/description/Wiki/configure_mods_fabric/8_more_apps.png)

9: Scroll down and select **Notepad**. After that click on the big **OK** button below.

![9](https://github.com/ricksouth/serilum-mc-mods/raw/master/description/Wiki/configure_mods_fabric/9_notepad_select.png)

10: You've now opened the config file in Notepad. Here you can edit the config values you'd like.

![10](https://github.com/ricksouth/serilum-mc-mods/raw/master/description/Wiki/configure_mods_fabric/10_replanting_crops_config_notepad.png)

11: In this case there is only one config value.

![11](https://github.com/ricksouth/serilum-mc-mods/raw/master/description/Wiki/configure_mods_fabric/11_config_line_select.png)

12: To change the config value, select the text after the colon. We're changing it from true to false.

![12](https://github.com/ricksouth/serilum-mc-mods/raw/master/description/Wiki/configure_mods_fabric/12_config_value_select.png)

13: Now the config value has been changed to false. In this case, it means that a hoe is no longer needed to automatically replant crops in the Replanting Crops mod. Save (and close) the file.

![13](https://github.com/ricksouth/serilum-mc-mods/raw/master/description/Wiki/configure_mods_fabric/13_config_value_changed.png)

14: All that's left is to relaunch your game.

![14](https://github.com/ricksouth/serilum-mc-mods/raw/master/description/Wiki/configure_mods_fabric/14_relaunch_game.png)

15: Done! You've configured the mod of your choice.

![15](https://github.com/ricksouth/serilum-mc-mods/raw/master/description/Wiki/configure_mods_fabric/15_done.png)


Made to assist people having questions about how to configure my mods on CurseForge. For an overview of all Serilum mods you can visit the [profile page](https://www.curseforge.com/members/serilum/projects) or the [overview website](https://minecraft.natamus.com/). Happy modding and thanks for reading!