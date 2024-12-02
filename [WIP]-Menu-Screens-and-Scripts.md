# Overview

The menus are a collection of Control scenes that allow the player to move around in the game's menus to get to certain places, and are primarily made of Button and Label nodes.

## In the Control Scene

Each menu is primarily made in a Control scene, which is where your standard Control nodes are, like **Buttons** and **ColorRect**. Kart-Racer uses several Control scenes to manage its menu system.

Here in title_screen.tscn, we have **4 Buttons**, a **Label** for both the title and build date, and **2 Sprite2d's** for the flags and the Battle Cat Car. These elements work together, alongside some script, to make a functional menu.

<img width="973" alt="Screenshot 2024-12-02 at 7 43 06 AM" src="https://github.com/user-attachments/assets/fa806529-1d3a-4abe-a453-dce3ea02cd6e">

Speaking of the script...

## Inside the Scripts

<img width="1123" alt="Screenshot 2024-12-02 at 8 06 09 AM" src="https://github.com/user-attachments/assets/fc2e202b-5f86-43d5-a038-9957bbfcdb69">

Despite there being pretty much nothing in this script, line 5-6 is very important for how these menus work. The _Single Player Button_ has a signal that connects from it to the script (These can be seen with a little _wifi signal_ on the right side of the node), which is attached to the TitleScreen main node, which is shown here:

<img width="276" alt="Screenshot 2024-12-02 at 8 09 04 AM" src="https://github.com/user-attachments/assets/6b44152e-0d51-45b5-8f08-d2779c466f01">

(Don't mind the FadeIn node, it'll be worked on later!)