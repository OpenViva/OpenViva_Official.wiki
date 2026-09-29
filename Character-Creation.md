### ⚠️ Only Viva scripts included in the SDK are supported!

### Supported Shaders:
* **lilToon:** version 2.3.4 or later
* **Unity Toon Shader (URP):** version 0.15.1-preview or later ([GitHub Link](https://github.com/Unity-Technologies/com.unity.toonshader/tree/release/0.15.1-preview))

### Step 1: Importing
1. To import your character, drag your model file into the **Project** window.
2. Drag the model from the **Project** window into the **Hierarchy**.

### Step 2: Set up Model
❕ The model structure must follow this hierarchy:
```
GameObject (Containing the Animator component)
├── Armature
└── Meshes
```
1. Add the **VivaDescriptor** component to the root GameObject.
2. Fill in the **Name**, **Author**, **Head Bone** field, and other required information.

### Step 3: Physics
1. **Note:** Cloth physics is an experimental feature and is subject to change. (Colliders are currently a Work in Progress).
2. Create a new empty GameObject as a child of your main GameObject. Name it based on the bone chain you wish to apply physics to.
3. Add a **Physics Bone** component to this new GameObject.
4. Drag the first bone in the chain into the **Bone Transform** field. 
   * *Example: If your tail chain is `Tail1 > Tail2 > Tail3`, drag `Tail1` into the field.*
5. ❕ Once configured, green spheres should appear along the bone chain, connected by lines. (You can customize these via the **Marker Color** setting).
6. Select a **Preset** to apply optimized physics values for in-game use.

### Step 4. Export
1. When you are done editing, select the main object of your model and click **`VivaSDK > Character Exporter`** on the top menu of Unity
- ❕ If the fields are empty, you didn't select the object first, or something went wrong
- ❕ In that case, drag the main object of your model where `VivaDescriptor` is into the "Your Character" field and type your "Character File Name"
2. Now press the **Export** button