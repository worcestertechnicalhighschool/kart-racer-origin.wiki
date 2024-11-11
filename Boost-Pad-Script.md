# Overview

This is the script that allows for the "boost pad" object to work. It includes applying a speed boost to the car upon its enter into the boost pad's `Area3D` and applying a temporary change to the user's camera.

# Physical Body

*This script requires an* `Area3D` *with a* `CollisionShape3D` *and a* `Timer`

>> ![image](https://github.com/user-attachments/assets/11ce09e7-e3df-4c33-b12e-7ce852e013ca)

`BoostPad` is a `StaticBody3D` and is the parent node,

`MeshInstance3D` is a `MeshInstance3D` and is the mesh of the boost pad,

`Area3D` is an `Area3D` which the player enters into,

`CollisionShape3D` is a `CollisionShape3D` and defines the area of its `Area3D` parent,

and finally, `CameraTimer` is a `Timer`.

# In Depth Analysis of Logic

## Applying a Boost
When a `VehicleBody3D` node enters a boost pad, specifically the Area3D of the boost pad, we do a few things. The first main thing done is the weighing of rotation degrees.

>> ![image](https://github.com/user-attachments/assets/a917c0c4-f652-43a7-a199-077c50d84f59)

We weigh the `x` and `z` `rotation degrees` of the body in order to determine the dominant direction the car is facing. We will then apply a vector of 100 on that axis. The direction, positive or negative in that direction, is determined by taking the sign of the rotation degrees, which we then use to give the user an accurate boost in the given direction.

## Tweening the Camera 

### Start

After applying the car's boost, we want to then apply camera tweens to allow the user a better playthrough of the game. Camera tweens will allow for the camera's fov and its orientation to change in a smooth manner. 

>> ![image](https://github.com/user-attachments/assets/124b6f85-3429-4ed0-9b83-c823c269fd11)


As we are looking to change two properties, we need two separate tweens, one to change fov, one to change orientation. These two tweens are labeled `fov_out_tween` and `center_of_mass_rotation_tween` respectively.

For the `fov_out_tween`, we are simply creating a tween, applying it to the `front_camera's`, the car's main camera, `fov`, setting it to 115 in a total of 0.3 seconds. Next, the `center_of_mass_rotation_tween` creates a tween to change the car's `camera_node's` x rotation degrees to 10 degrees in 0.3 seconds. A question that may come up here is "why `camera_node`? I thought the `front_camera` variable represented the main camera." This is a valid question that makes logical sense. If you're trying to change the camera's orientation, why change it's parent's orientation? This is because we don't want the actual camera's orientation changing, instead we want the camera's parent's orientation to change so that the camera moves up. Why move up? Simply so that the user can see the track ahead of them, which may be harder to do at the previous `front_camera_parent's` orientation due to the increase in fov.

The last part of this snippet of code starts our `CameraTimer`, which will run for 2.5 seconds before timing out, indicating the end of the fov change. This means that the fov and the camera orientation must change back at the end of this timer.

### End

>> ![image](https://github.com/user-attachments/assets/50468a6c-9508-4c7d-b695-a8273cde47af)

As said previously, we must detect when the `CameraTimer` times out so that we can tween the camera's orientation back to it's former orientation. This is done through the `_on_camera_timer_timeout()` signal that was pre-coded by Godot. Using this, we find when the timer is finished, and simply create two tweens, `fov_in_tween` and `center_of_mass_reversion_tween`, to revert their `fov` and `rotation_degrees` properties respectively, back to their former values.