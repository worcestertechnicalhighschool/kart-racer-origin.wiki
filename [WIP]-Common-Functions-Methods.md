Godot is filled with many functions and methods that can be used to change an **insane** amount of data within the engine by itself, it can seem kind of daunting with just how many there are!

When writing in GDScript, having a tab open for the **Official Documentation** will always be a help, but this page will go over a few functions/methods you might see several times in some scripts.

## `get_tree()`
A simple function that nabs the current tree you're in. This is mostly used when using `get_tree().change_scene_to_file()`, which (as the name suggests), changes the current scene to a different scene that is listed in the last set of parenthesis.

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

Here, `get_tree().change_scene_to_file()` is being used to change the scene to Steamy Scrapyard when a timer finishes. Note the way the scene file is formatted. Each slash goes through a folder the file is in, and the `.tscn` is the actual file. If you don't want to manually type all of that in there (and honestly why would you?), you can drag the scene file into the parenthesis and it will autofill the space with its location.
