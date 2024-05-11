# Create the object animation

1. Add a new `Node3D` in the scene, name it as the object name you want to animate (e.g. Door)
2. Add another `Node3D` as a child of the previously created `Node3D`, name it Pivot (e.g. Door_Pivot)
3. As a child of the previously created pivot, add the model you want to animate. It may be an imported model in a scene
4. In the pivot, add an `AnimationPlayer` node. Make sure that the _Root Node_ in the _Inspector_ is set to your pivot (e.g. Door_Pivot in this case)

![image](https://github.com/Jeanmilost/Godot/assets/22838173/36bd2733-e6dd-4969-964b-94d757310c9b)

5. Select the `AnimationPlayer`, click on the _Animation_ button, and name your animation (e.g. door_opening)

![image](https://github.com/Jeanmilost/Godot/assets/22838173/9936889e-13dc-4602-8dec-c26f435a40d3)

6. On the right of the timeline, edit the total animation time, e.g. set it to 6 (seconds) in this case

![image](https://github.com/Jeanmilost/Godot/assets/22838173/ebc2cead-8faa-47ea-a90f-200dc9b27943)

7. Click on the _Add Track_ button, select the track you want to animate, for example in this case, select _3D Rotation Track_

![image](https://github.com/Jeanmilost/Godot/assets/22838173/04a56767-4fb3-4785-b555-733513bf16c9)

8. On the timeline, right click on the first time you want an event appears, and select _Insert Key_. A red point should appear

![image](https://github.com/Jeanmilost/Godot/assets/22838173/f36621d5-4233-4e58-bfe4-2296e54ab1e7)

9. Click on the red point and edit the frame properties in the _Inspector_ on the right

![image](https://github.com/Jeanmilost/Godot/assets/22838173/52a98cc5-ca72-494a-917d-a9cd887e4eb9)

10. Repeat the points 8 to 9 until all your frames are created
11. On the right of the track, select the interpolation mode you want to apply between the frames. You can also activate the repeat button if required

![image](https://github.com/Jeanmilost/Godot/assets/22838173/afc350a3-9b9f-4cff-a655-aa8338c14721)

12. Once created, you can play your animation with the control panel on the left

![image](https://github.com/Jeanmilost/Godot/assets/22838173/4def8f3d-174c-47d0-bda4-1ce7e137fd61)

# Add a sound to the animation

1. Add a new track and select _Audio Playback Track_
2. Right click in the timeline where the sound you want to play should start, and select _Insert Key_. A new yellow point should appear
3. Click on the yellow point and drop the sound you want to play under the _Stream_ property, in the _Inspector_ on the right. A representation of your audio wave should replace the previously added yellow point

![image](https://github.com/Jeanmilost/Godot/assets/22838173/9ab960c6-7cb0-4fed-aab3-503f3627d32d)

4. You can add several sounds in the same way by repeating the points 2 to 3. You can also move the sound to another location by clicking and dragging it, shorter a sound by clicking on the right of the box and moving the size cursor, or mix 2 sounds together by selecting the transition on the right of the track

# Run several animations together

You can create and run several animations together. For example you can animate a door opening while the camera is walking in the direction of the door. For that, animate the camera in the same way you animated the door (see _Create the object animation_ above), switch to the camera, and run the both animation together by a script like this:

```
# Switch to the door camera and run the door animation
func RunDoorAnim():
    # show the animation camera
    $Scene/Environment/Door/Camera_Pivot/Door_Camera.current = true

    # start the door animation
    if !$Scene/Environment/Door/Door_Pivot/AnimationPlayer.is_playing():
        $Scene/Environment/Door/Door_Pivot/AnimationPlayer.play("door_opening")
	
    #start the camera animation
    if !$Scene/Environment/Door/Camera_Pivot/AnimationPlayer.is_playing():
        $Scene/Environment/Door/Camera_Pivot/AnimationPlayer.play("camera_walking")
```
