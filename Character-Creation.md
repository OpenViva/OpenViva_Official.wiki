### Only Viva scripts included in the SDK are supported!

### Supported shaders:
- lilToon 2.3.4 or later
- Unity Toon Shader 0.15.1-preview or later for URP ([GitHub Link](https://github.com/Unity-Technologies/com.unity.toonshader/tree/release/0.15.1-preview))

### Step 1. Importing
- To import your character, drag any model file into your Unity project
- Drag the model from the Assets window into the scene Hierarchy window

### Step 2. Set up Model
-❕The structure of your model should be:
```
GameObject (where Animator component sits)
├── Armature
├── Meshes
```
1. Add "VivaDescriptor" component to the main GameObject
2. Fill in the character Name, Author, Head Bone field, and other relevant info

### Step 3. Physics
1. Adding cloth physics is an experimental feature and might change in the future (also, colliders are WIP rn)
2. Create a new empty child object under your main GameObject and name it after the chain of bones that you want to add physics to
3. Add a Physics Bone component to the new GameObject
4. Drag the first bone in the chain; for example if your tail has `Tail1 > Tail2 > Tail3` then drag `Tail1` into the "Bone Transform" field
- ❕ Now there should be green **(can be changed with Marker Color)** spheres connected with lines along the whole chain of bones
5. Choose a Preset to import values that look good in game

### Step 4. Export
1. When you are done editing, select the main object of your model and click **`VivaSDK > Character Exporter`** on the top menu of Unity
- ❕ If the fields are empty, you didn't select the object first, or something went wrong
- ❕ In that case, drag the main object of your model where `VivaDescriptor` is into the "Your Character" field and type your "Character File Name"
2. Now press the **Export** button