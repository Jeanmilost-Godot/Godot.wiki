This document is written for Blender 4.0

# 1️⃣ Prepare the character mesh (important)
- Select your character mesh
- Go to Object Mode
- Apply transforms: _Ctrl + A → All Transforms_. This prevents animation and deformation issues later.

# 2️⃣ Add an Armature (bones)
- _Shift + A → Armature → Single Bone_
- A bone appears at the world origin
- Select the armature
- In _Properties → Armature_ (green stick icon): Enable In Front (so bones are visible through the mesh)

<img alt="Rig-Bone-To-Front" src="https://github.com/user-attachments/assets/7c94ad5b-9841-4598-acb1-8e994b01648c" />

# 3️⃣ Edit the bones (Edit Mode)
- Select the armature
- Press _Tab → Edit Mode_
- Move and shape the bone to fit the character:
```
G → move
R → rotate
S → scale
```
<img alt="Rig-Edit-Bone" src="https://github.com/user-attachments/assets/cc2eab0e-277f-460d-92e2-fce65f005f62" />

## Extrude more bones
- Select a bone tip
- Press _E_ to extrude
- Typical chain:
```
Spine
Head
Arm → Forearm → Hand
Thigh → Shin → Foot
```

📌 Don’t worry about perfection — you can refine later.

# 4️⃣ Parent mesh to armature (automatic weights)
- Select the mesh first
- Shift-select the armature (armature last!)
- Press: _Ctrl + P → With Automatic Weights_

Blender creates vertex groups automatically.

# 5️⃣ Test deformation (Pose Mode)
- Select the armature
- Switch to Pose Mode
- Select a bone
- Press _R_ and rotate it

✔️ The mesh should move with the bone

❌ If it doesn’t → weight issue (fix later)

# 6️⃣ Start animating (keyframes)
- Set animation length
- Timeline bottom bar (e.g. frames 1–60)
- Basic pose animation workflow

1. Frame 1
- Pose the character
- Select all pose bones (_A_)
- Press:
```
I → Location Rotation Scale
```

2. Move to frame 30
- Change the pose
- Select bones
- Press:
```
I → Location Rotation Scale
```

3. Press Play (Spacebar)

🎉 You just made your first bone animation.

# 7️⃣ Move the whole character
To avoid breaking the rig:
1. In Edit Mode
2. Add a root bone at the feet or hips
3. Parent all bones to that root
4. Animate only the root for movement

# 8️⃣ Common beginner mistakes (avoid these)
❌ Animating in Object Mode

❌ Forgetting to apply transforms

❌ Not selecting armature last when parenting

❌ Moving bones in Edit Mode to animate (only Pose Mode!)

# 9️⃣ Optional but VERY helpful
## Auto-rig (faster)
- Enable Rigify addon
- Generate a full humanoid rig automatically

## Weight fix
- Select mesh → Weight Paint mode
- Paint red (influence) where deformation is bad

# Minimal key shortcuts summary
<img alt="image" src="https://github.com/user-attachments/assets/e3f402cc-8456-4f6e-b163-28e2133c40e4" />
