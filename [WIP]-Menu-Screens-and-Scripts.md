# Overview

The menus are a collection of Control scenes that allow the player to move around in the game's menus to get to certain places, and are primarily made of Button and Label nodes.

## In the Control Scene

Each menu is primarily made in a Control scene, which is where your standard Control nodes are, like **Buttons** and **ColorRect**. Kart-Racer uses several Control scenes to manage its menu system.

Here in title_screen.tscn, we have **4 Buttons**, a **Label** for both the title and build date, and **2 Sprite2d's** for the flags and the Battle Cat Car. These elements work together, alongside some script, to make a functional menu.

![Screenshot 2024-12-02 at 7 43 06 AM](https://github.com/user-attachments/assets/3b401bd2-cb4a-491c-8641-a837acd1f8df)

Speaking of the script...

## Inside the Scripts

![image](https://github.com/user-attachments/assets/81e6e9c8-32b3-45e6-8d18-db2f3e68bf0c)


This is the code for the Title Screen. The _Single Player Button_ has a signal that connects from it to the script (These can be seen with a little _wifi signal_ on the right side of the node), which is attached to the TitleScreen main node, which is shown here:

<img width="276" alt="Screenshot 2024-12-02 at 8 09 04 AM" src="https://github.com/user-attachments/assets/6b44152e-0d51-45b5-8f08-d2779c466f01">

When the **Single Player, Controls, or Quit Buttons** are pressed, the code_ get_tree().change_scene_to_file("")_ is used to change the current file scene to whatever is in the quotations.