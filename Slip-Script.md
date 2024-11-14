# Over View 
This script cause the player to spin out upon colliding with it

# Script Requirements
_This script requires a **Area3D**, **CollisionShape3D**, and a **Timer**_

# Analysis
When a Vehicle3D node comes into contact with the CollisionShape3D it goes through all the children of the Vehicle3D for any VehicleWheel3D. 
The VehicleWheel3D's friction is reduced to zero and a torqe impulse is applied to force the car to spin. 
Then the cars x and y velocity is divided by 5 to keep a bit of foward momentum to make the slip effect look better.
As for the camera we set the top level to true and then after setting it to false we return the camera to its original position and rotation.

>> <img width="522" alt="image" src="https://github.com/user-attachments/assets/a123917a-0c59-4a79-8779-c3f37b872f83">

After this the timer is started and depending on how long the time was set, this controls how long the car will spin out for. 
During the cars spinout it will begin ot flash between transparent and visible. 
This is done by taking all the children of Vehicle3D and looking for all MeshInstance3D's and turning them.
If your Godot is set to compatability mode the flashing effect will not work due to transparency not being available.

>> <img width="505" alt="image" src="https://github.com/user-attachments/assets/e168673b-2f26-48c2-97f8-a03a05666b0f">

Reseting the values to normal after the timer ends.

>> <img width="469" alt="image" src="https://github.com/user-attachments/assets/6c9b8bf4-6c83-4321-83ce-6eff401e4218">