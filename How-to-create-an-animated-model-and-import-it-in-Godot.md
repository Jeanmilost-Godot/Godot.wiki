# Create the model

Several tools can be used to create a model, here [Makehuman](http://www.makehumancommunity.org/) will be used, as it is free and easy to use.

Create and personalize your model. Once finished, make sure that the **_Game Engine_** skeleton is selected under the **_Pose/Animate_** tab.

![image](https://github.com/Jeanmilost/Godot/assets/22838173/5c199a54-462d-49c6-9e95-17f5bee46410)

Select _**Filmbox (.fbx)**_ under _**Mesh Format**_, make sure **_Feet on ground_** and **_Binary FBX_** are selected under _**Options**_ on the right. Other options may be let as default. Once ready, click on the _**Export**_ button on the top right.

![image](https://github.com/Jeanmilost/Godot/assets/22838173/49b1d57d-d496-4894-a7d6-0283282ee8ae)

# Animate the model

Open a web browser and go to [Mixamo](https://www.mixamo.com/) library page.

Once logged, click on the _**Upload Character**_ button, and import the Filmbox model file you previously created. You can let all options by default and just follow the wizard instructions.

When your model is visible in the right view, select the animation you want to use in the left tree.

You can adjust the animation parameters in the right panel.

![image](https://github.com/Jeanmilost/Godot/assets/22838173/29b45c9f-2e80-49db-9676-1c048e3b95d3)

Once the animation is ready, export it by clicking the _**Download**_ button on the right panel. Select _**FBX Binary (.fbx)**_ as _**Format**_, _**With Skin**_ as _**Skin**_, and let the other parameters by default.

![image](https://github.com/Jeanmilost/Godot/assets/22838173/c1b53359-e866-4748-b8f6-0f09a7637bac)

Export one model for each animation you want your model to support.

# Combine all animations together

This time [Blender](https://www.blender.org/) will be used.

Create a new scene and clear it completely. Import the first Filmbox (.fbx) animated model file.

Ensure the _**Layout**_ tab is selected on the top, and on the view right, change the rendering mode: select _**Flat**_ under _**Lighting**_, and _**Texture**_ under _**Color**_. This way you will show the textured model.

![image](https://github.com/Jeanmilost/Godot/assets/22838173/759750bc-7d2e-43b8-8e04-0565c29b6627)

Switch the timeline editor to _**Dope Sheet**_.

![image](https://github.com/Jeanmilost/Godot/assets/22838173/680081e7-3853-476a-adb3-334d6b2746d7)

Select the _**Action Editor**_.

![image](https://github.com/Jeanmilost/Godot/assets/22838173/835238e8-e3a1-4a03-a694-747d2ee809fa)

Rename your animation. It will be stored when you press the _Enter_ key.

![image](https://github.com/Jeanmilost/Godot/assets/22838173/0435e656-9703-4722-a01c-123db53cf302)

Now import the next Filmbox (.fbx) animated model file. Ensure it is selected and rename the animation. Again it will be stored after the _Enter_ key is pressed.

![image](https://github.com/Jeanmilost/Godot/assets/22838173/1ff285e9-5ef1-4afd-9c9e-ab1db67f5588)

Now you can delete the latest imported model, its animation is already stored.

Repeat the above process for each animation you want to add to the model.

Once all animations are imported, switch to the _**Nonlinear Animation**_ editor.

![image](https://github.com/Jeanmilost/Godot/assets/22838173/490191b2-12e5-4547-9ee1-90df03046039)

Convert the animation by pressing the _**Push Down Action**_ button.

![image](https://github.com/Jeanmilost/Godot/assets/22838173/c1734dd3-c480-4c8f-9d96-b176f959ee44)

Make sure that the first animation is selected, and in the _**Add**_ menu, select the _**Add Action Strip**_ item.

![image](https://github.com/Jeanmilost/Godot/assets/22838173/12d6b3d4-3c94-4cce-8a90-c0febb945464)

Select the next animation to import, and move it to its correct location in the timeline.

![image](https://github.com/Jeanmilost/Godot/assets/22838173/c573797c-c17f-4a3b-a67d-cdf13696a7db)

Repeat the process for each animation to combine.

Now select the _**Animation**_ tab on the top, and under the _**End**_ field on the bottom right of the view, set the end frame to the last frame of the last animation.

![image](https://github.com/Jeanmilost/Godot/assets/22838173/d86ced1e-8fe0-448c-b6e2-a4b0bf0cf997)

You can also play the whole animations to check if all are well combined.

Now select the _**File**_ -> _**Export..**_. -> _**glTF 2.0 (.glb/.gltf)**_ item

![image](https://github.com/Jeanmilost/Godot/assets/22838173/95c0219b-735b-4ed7-9f4b-e9b64c410c35)

Let the options by default and select a model file name.

![image](https://github.com/Jeanmilost/Godot/assets/22838173/bfc7220a-e5a1-48f2-b0db-834da8f35df0)

When ready, click on the _**Export glTF 2.0**_ button on the bottom.

# Import and animate the model in Godot

Import the glTF 2.0 (.glf) model file you just exported in your [Godot](https://godotengine.org/) project. Create a new scene and add a _CharacterBody3D_ as root node. Add a child _Node3D_, and put your model as a child of this newly added _Node3D_.

Right click on the model you just added to your scene and select the _**Make Local**_ item. This way the internal components of the model will be accessible, although in read-only mode.

![image](https://github.com/Jeanmilost/Godot/assets/22838173/c7b8e1e4-1b6d-4a0b-a71f-348b5e8f8bae)

Under the root node, add a new _AnimationTree_ child, and under the _**Tree Root**_ field in the inspector on the right, select _New AnimationNodeStateMachine_.

![image](https://github.com/Jeanmilost/Godot/assets/22838173/ae683634-41f7-420f-abf7-fb903abac769)

Under the _**Anim Player**_ field, select the _AnimationPlayer_ visible in the model children.

![image](https://github.com/Jeanmilost/Godot/assets/22838173/9d539fb6-fb73-497a-ba1d-e5ef9bbfe003)

Select the _Node3D_ in the tree on the left, and in the _**Transform**_ fields of the inspector on the right, correct the model position and rotation, if required.

![image](https://github.com/Jeanmilost/Godot/assets/22838173/41c38dd5-4c64-4709-bd89-8962059c0391)

Now you can add and configure your animations in the tree editor.

![image](https://github.com/Jeanmilost/Godot/assets/22838173/cfb23f15-1293-4ea9-a1c1-6a64f46d5fe7)

![image](https://github.com/Jeanmilost/Godot/assets/22838173/3221aae7-82de-4a5d-ae4a-6f15d65ec385)

Don't forget to add and configure the model collider, and to rename your nodes to keep a comprehensive scene. Your animated model is now ready to be used in your scenes.

![image](https://github.com/Jeanmilost/Godot/assets/22838173/d79b995e-4935-4a4c-98e1-502f1d3144ae)

# Control the animations from a script

Below is a sample of a script allowing to control the model animation regarding the current user action.

```
extends CharacterBody3D

# player constants
const g_WalkingSpeed  = 1.5
const g_RotationSpeed = 4

###
# Called every frame at a fixed rate, which allows any processing that requires the physics values
#@param delta - elapsed time in seconds since the previous call
##
func _physics_process(delta):
	# rotate the player
	if Input.is_action_pressed("turn_right"):
		rotation.y -= delta * g_RotationSpeed 
	elif Input.is_action_pressed("turn_left"):
		rotation.y += delta * g_RotationSpeed

	# move the player
	if Input.is_action_pressed("move_forward"):
		var direction = $Pivot.global_transform.basis.z.normalized()

		velocity.x = direction.x * g_WalkingSpeed
		velocity.z = direction.z * g_WalkingSpeed
	else:
		velocity.x = move_toward(velocity.x, 0.0, g_WalkingSpeed)
		velocity.z = move_toward(velocity.z, 0.0, g_WalkingSpeed)

	# change the animation state depending on the user action
	$AnimationTree.set("parameters/conditions/isIdle",    velocity == Vector3.ZERO)
	$AnimationTree.set("parameters/conditions/isWalking", velocity != Vector3.ZERO)
	
	move_and_slide()
```

This script need to be attached to the root _CharacterBody3D_ of the scene containing the animated model to work.
