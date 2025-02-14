# Overview

The Title Screen is the first thing the player sees when entering the game. As such, it features several **Button**, **Label**, and **TextureRect** nodes.

## title_screen.tscn

Here in title_screen.tscn, we have **4 Buttons**, a **Label** for both the title and build date, and **2 TextureRects** for the flags and the Battle Cat Car. These elements work together, alongside some script, to make a functional title screen.

![skylinedrivers_titlescreen](https://github.com/user-attachments/assets/e2d23589-8272-42bf-b1d1-9078f1c5e771)

Speaking of the script...

## title_screen.gd

![image](https://github.com/user-attachments/assets/81e6e9c8-32b3-45e6-8d18-db2f3e68bf0c)


This is the code for the Title Screen. The _Single Player Button_ has a signal that connects from it to the script (These can be seen with a little _wifi signal_ on the right side of the node), which is attached to the TitleScreen main node, which is shown here:

![image](https://github.com/user-attachments/assets/a11db4e8-cae3-4c79-84d4-8b5f1bf392eb) 

Each of the nodes with the wifi-signal are interacting with the main script of the scene, which happens to be title_screen.gd! When the **Single Player, Controls, or Quit Buttons** are pressed, the code_ get_tree().change_scene_to_file("")_ is used to change the current file scene to whatever is in the quotations.