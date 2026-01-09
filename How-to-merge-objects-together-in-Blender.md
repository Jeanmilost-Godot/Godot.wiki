This document was written for Blender 4.0.

# Merge object together using a Boolean Union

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

# Merge object together using a Voxel Remesh (Fast, All-in-One Merge)

Best when you have many objects or messy intersections.

## Steps
- Select all objects
- _Ctrl + J _(join temporarily)
- Enter Sculpt Mode
- Open Remesh panel
- Set Voxel Size (lower = more detail)
- Click Remesh

## Result
- All visible geometry becomes one watertight mesh
- Perfect for 3D printing, sculpting, or baking
- Topology is regenerated (not ideal for animation)

# Merge object together using a Remesh Modifier (Non-Sculpt)

## Steps
- Select all objects
- _Ctrl + J_
- Add Remesh Modifier
- Choose Voxel
- Adjust voxel size
- Apply modifier

## 🔍 Which should be used

<img alt="image" src="https://github.com/user-attachments/assets/ded38134-fbe6-4c97-9810-07204d6056af" />

## ⚠️ Common Mistakes

- Not applying scale before Boolean
- Using Fast solver instead of Exact
- Expecting _Ctrl + J_ to fuse geometry
- Remeshing with too large voxel size
