# Overview

The lap system works off a checkpoint scene when you go through all the checkpoints it will update the laps. These are also used to determine where the player will respawn.

# Required Nodes

Area3D, CollisionShape3D, and checkpoint.gd

# Detailed Analysis 

checkpoint.gd exports the START_OR_FINISH_LINE variable and the MAX_LAP variable. START_OR_FINISH_LINE changes the functionality for the checkpoint scene and atleast one of them is required for the checkpoint system to work properly MAX_LAP has no affect on checkpoints without START_OR_FINISH_LINE. The first thing the checkpoint does is find the car scene and change the UI element so that the MAX_LAP is the same. Then when ever a VehicleBody3D enters its stores that car in the cars_entered varaible it also sets the cars respawn variable to a list with is position and rotation of the checkpoint.