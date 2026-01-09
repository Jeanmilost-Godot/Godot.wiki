This document was written for Blender 4.0.

# Boolean Union

This method should be used when the objects already intersect cleanly.

## Steps
- Select one object (this will become the final object)
- Go to Modifier (_tab → Add Modifier → Boolean_)

<img alt="Blender-Merge_Obj-Step-1" src="https://github.com/user-attachments/assets/6a683682-3ed2-4560-8e06-b73ec20e163e" />

- Set:
  - Operation: Union
  - Solver: Exact (recommended)

<img alt="Blender-Merge_Obj-Step-2" src="https://github.com/user-attachments/assets/27eabfe7-02a3-44a3-9c41-0756e1d185d2" />

- Pick the second object as the target

<img alt="Blender-Merge_Obj-Step-3" src="https://github.com/user-attachments/assets/200fdb80-0e18-459d-ad95-8fea969209aa" />

- Apply the modifier

<img alt="Blender-Merge_Obj-Step-4" src="https://github.com/user-attachments/assets/8710b684-ccf4-4104-894b-7166b847e16d" />

- Repeat for each remaining object
- Delete the original objects once done

## Result
- Geometry is fused
- Internal faces are removed
- Clean topology if meshes are clean

## Tips
- Apply Scale first: _Ctrl + A → Scale_

Avoid non-manifold geometry for best results

# Voxel Remesh (Fast, All-in-One Merge)

Best when you have many objects or messy intersections.

## Steps
- Select all objects
- _Ctrl + J_ (join temporarily)
- Enter Sculpt Mode
- Open Remesh panel
- Set Voxel Size (lower = more detail)
- Click Remesh

## Result
- All visible geometry becomes one watertight mesh
- Perfect for 3D printing, sculpting, or baking
- Topology is regenerated (not ideal for animation)

# Remesh Modifier (Non-Sculpt)

## Steps
- Select all objects
- _Ctrl + J_
- Add Remesh Modifier
- Choose Voxel
- Adjust voxel size
- Apply modifier

# Join textured objects

## Steps
- Select all objects you want to merge (_Shift + click_ each object, or Box select with '_B_' key)
- Make sure the last object selected (the active object, highlighted in lighter orange) has the material setup you prefer
- Press _Ctrl + J_ to join them into a single object

## Important

This preserves textures because each face keeps its assigned material. The joined object will have multiple material slots - one for each unique material from the original objects.

## What Happens to Materials
- All materials from the merged objects are added to the combined object's material slots
- Each face retains its material assignment
- UV maps are preserved for each mesh section
- You'll see multiple material slots in the Properties panel under the Material Properties tab

## Common Issues and Solutions

### If textures appear to be lost
- Check that you're in the correct viewport shading mode (press '_Z_' and select "_Material Preview_" or "_Rendered_")
- Verify that all materials are using the same shader type (usually Principled BSDF)
- Make sure UV maps weren't accidentally cleared

### To clean up duplicate materials

After joining, you might have materials like "_Material.001_", "_Material.002_" that are duplicates. You can consolidate these by selecting faces and reassigning them to a single material slot, then removing unused slots.

**Step-by-Step Material Cleanup**

1. Identify Duplicate Materials
- Select your joined object
- Go to the Material Properties panel (sphere icon in Properties panel)
- Look at the material slots - you'll see something like:
   ```
   Material
   Material.001
   Material.002
   Wood_Texture
   Wood_Texture.001
   ```
   The .001, .002 suffixes indicate duplicates created during the join.
2. Enter Edit Mode
- With your object selected, press Tab to enter Edit Mode
- Make sure you're in Face Select Mode (press '_3_' or click the face icon in the header)
3. Select Faces with Duplicate Material
- In the Material Properties panel, click on the duplicate material slot (e.g., "_Material.001_")
- Click the Select button below the material slots list
- All faces using that material will now be highlighted/selected
4. Reassign to the Original Material
- In the material slots list, click on the original material (e.g., "_Material_" without the _.001_)
- Click the Assign button
- The selected faces now use the original material instead
5. Remove the Now-Unused Duplicate Slot
- Click on the duplicate material slot (e.g., "_Material.001_") to select it
- Click the minus (_-_) button next to the material slots list
- This removes the unused slot
6. Repeat for Other Duplicates
- Repeat steps 3-5 for each duplicate material (_Material.002_, _Wood_Texture.001_, etc.)
7. Verify Your Work
- Press Tab to return to Object Mode
- Check that your textures still look correct
- Press Z and choose "_Material Preview_" or "_Rendered_" to see textures

**Quick Tip** Check Before Removing
Before removing a material slot, make sure no faces are using it. If the Select button highlights faces, you need to reassign them first. If nothing gets selected, the slot is already unused and safe to remove.
This process consolidates all identical materials into single slots, making your material list cleaner and easier to manage.

# 🔍 Which should be used

<img alt="image" src="https://github.com/user-attachments/assets/ded38134-fbe6-4c97-9810-07204d6056af" />

# ⚠️ Common Mistakes

- Not applying scale before Boolean
- Using Fast solver instead of Exact
- Expecting _Ctrl + J_ to fuse geometry
- Remeshing with too large voxel size
