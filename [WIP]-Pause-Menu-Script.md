# Overview
The pause menu is... well... how you pause the game. It mainly works with a function in car.gd that listens for the pause input.

## Code (car.gd)

![Screenshot 2024-12-03 at 7 17 46 AM](https://github.com/user-attachments/assets/dcf03335-7808-4b11-aa91-e443c92cb1e0)

_(Disregard line 86 for this page)_
Line 89 features our main function for the pause menu, pause_listen(). This function waits for the pause button to be pressed (in this case the Escape Key), and if it is pressed, it inverses the visibility of both the regular car UI and the pause menu UI. By using _not_, we can simplify the reversing process instead of making it like 5 lines, we can shorten it to 2.

Line 84 calls this function in the physics_process function so it is always listening.

## Code (pause_menu.gd)

![Screenshot 2024-12-03 at 7 23 55 AM](https://github.com/user-attachments/assets/37755e8f-1448-4ff4-af47-af8fc95f35ab)

These 2 functions... font do much as of right now, but for the sake of documentation, they will be explained. 
_on_resumed_pressed() is a signal function that just passes. Later it will actually resume the game as it should, but our focus is on other things as of now.
_on_quit_pressed() is another signal function that, when pressed, brings you back to the title_screen.tscn scene.