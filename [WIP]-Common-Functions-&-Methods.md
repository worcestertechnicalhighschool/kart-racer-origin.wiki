Godot is filled with many functions and methods that can be used to change an **insane** amount of data within the engine by itself, it can seem kind of daunting with just how many there are!

When writing in GDScript, having a tab open for the **[Official Documentation](https://docs.godotengine.org/en/stable/index.html)** will always be a HUGE help, but this page will go over a few functions/methods you might see several times in some scripts.

## `get_tree()`
A simple method that nabs the current tree you're in. This is mostly used when using `get_tree().change_scene_to_file()`, which (as the name suggests), changes the current scene to a different scene that is listed in the last set of parenthesis.

An example of how this works is shown below:

```
Extends Node3d

@onready var example_var := true

func scene_change():
        if example_var:
                get_tree().change_scene_to_file("[Name of Scene File]")
```

An in-project example is also shown here:

![Screenshot 2025-02-11 at 7 41 49 AM](https://github.com/user-attachments/assets/9c72baeb-08bd-416d-bcb9-16c9838debe9)

Here, `get_tree().change_scene_to_file()` is being used to change the scene to Steamy Scrapyard when a **[Timer Node](https://docs.godotengine.org/en/stable/classes/class_timer.html)** finishes. Note the way the scene file is formatted. Each slash goes through a folder the file is in, and the `.tscn` is the actual file. If you don't want to manually type all of that in there (and honestly why would you?), you can drag the scene file into the parenthesis and it will autofill the space with its location.


## `_trigger_animation()`
This function is located inside of **track_select.gd**, which is located inside of **track_select.tscn**. This script works together with the **UITransition** scene to allow screen fade-ins and fade-outs to play.

The function takes a button as a parameter (to be more specific, a button on the Track Select screen), stops all currently playing music, and plays a small sound effect.

![image](https://github.com/user-attachments/assets/f4bcaf07-2fd0-4aff-a756-6c65b7c2ef5b)

This function is called several times within this script, each time with each button on the Track Select screen, as shown here:

![image](https://github.com/user-attachments/assets/76b65803-4733-4bb3-9b48-e0b23bdc69c5)

Each of these smaller functions are connections made from the respective buttons, and when pressed, the input gets passed through the **_trigger_animation** function from before. This includes the Go Back button. This script also features another function that handles when the animation ends.

## `_on_ui_transition_animation_end(is_fade_out: bool) -> void:`

This is a specific connection-function that is at the end of the track_select.gd. It waits for the animation to end (this is the `is_fade_out` part), and when it does, it checks what button has been pressed. If it was the "return to main menu" button, it does just that. If it was any other button (lets say Curve Test), it will go to that scene, but in an interesting way.

![image](https://github.com/user-attachments/assets/d3fb0058-ef11-4ec9-924d-fc42046e0bfc)


On line 44, it takes the folder of **map_scenes** and adds in the name of the button pressed (the parameter from earlier). This way, all buttons that **are not** the main menu button get sent to their respective track.

## `_fade_out()` ; `_fade_in()` ; `_fade_in_title_screen()`

This section interacts with the **UITransition Scene**, which features an [AnimationPlayer Node](https://docs.godotengine.org/en/stable/classes/class_animationplayer.html). This is quite a complex Node, so for more information regarding it, see the AnimationPlayer Page on this Wiki. These 3 are functions that are seen in `ui_transition.gd`. Each of them does very similar things, but in a different style.

![image](https://github.com/user-attachments/assets/de2362c5-c172-468e-b508-f03a7722477f)

In `_fade_out()`, we access the [ColorRect](https://docs.godotengine.org/en/stable/classes/class_colorrect.html), a node that makes a solid shape of a certain color.