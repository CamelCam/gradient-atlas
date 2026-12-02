# Gradient Atlas

Make color gradients in Blender, bake them side by side into one texture, and
project UVs onto them. All objects share one image and one material.

Tested on Blender 5.3.

## Install

1. In Blender: **Edit > Preferences > Get Extensions**.
2. Open the arrow menu at the top right and choose **Install from Disk**.
3. Pick `gradient_atlas-1.2.0.zip`. If you are updating, restart Blender after.

The panel is in the 3D Viewport sidebar (press **N**), on the **Gradient** tab.
Use Material Preview or Rendered shading to see the result.

## Use

1. **New Gradient**, then edit the color ramp as in the shader editor. The `+`,
   `-` and copy buttons beside the list add, remove and duplicate gradients.
2. Select faces in Edit Mode, or whole mesh objects in Object Mode.
3. Pick an **Output**, a gradient and a direction, then press **Apply Gradient**.

The box at the bottom left of the viewport (or **F9**) changes the options of
the last apply and updates the model.

### Output: texture or vertex colors

| Output | What it does | Use it when |
|---|---|---|
| **Texture** | Points the UVs at the shared atlas image. Editing a gradient updates every model that uses it. | You want to keep editing gradients, or the model needs no smooth fades. |
| **Vertex Colors** | Writes the exact ramp color into the mesh, once per face corner, in full floating point. No image and no UV changes. | The game engine compresses the texture and the gradient bands. |

Vertex colors are written when you press Apply. If you change the ramp
afterwards, **apply again**: they do not follow it the way the texture does.
They live in a color attribute named `GradientColor`, so a color attribute you
painted yourself is left alone. Detail is limited by the mesh: a color only
exists at the corners, and fades between them in a straight line.

### Options

| Option | What it does |
|---|---|
| Output | Texture (the atlas) or Vertex Colors. See above. |
| X / Y / Z | The gradient runs along that axis. **Axes** picks world or object axes. |
| View | Bottom to top as you currently see the model. |
| Line | Press **Drag Line and Apply**, then drag across the model. |
| Use Line Ends | Line only. The gradient begins and ends where you dragged. Otherwise the line only sets the direction. |
| Fit To | **Each Object**, **Each Mesh Piece** (connected parts of the selection) or **Whole Selection** (one gradient across everything). |
| Range Start / End | Use only part of the gradient. |
| Offset | Slide that part along the gradient. |
| Flip | Reverse the direction. |
| Assign Material | Give the faces the shared material: the atlas one for Texture, a texture-free one that shows the vertex colors for Vertex Colors. |

### Atlas Texture

- **Slots, Strip Width, Height** set the image size. The default is 256 x 256
  with 16 slots. Changing them moves existing UVs to match, and the atlas adds
  slots by itself when it fills up.
- **Live Update** re-bakes while you edit color stops.

### Export

- **Export FBX for Roblox** saves the models with the texture inside.
- **Export Atlas PNG** saves the texture on its own, for any game engine.

## Where gradients are saved

Gradients and the baked atlas are stored **inside the .blend file**. Save the
.blend to keep them. A separate PNG exists only after **Export Atlas PNG**.

## Export to Roblox

1. In the **Export** section of the panel, press **Export FBX for Roblox**.
2. Choose where to save. Tick **Selected Only** to leave other objects out.
3. Import the FBX with Roblox Studio's 3D Importer.

Vertex colors go into the FBX as they are, as sRGB, and Roblox shows them as
set (checked on 2026-12-01 against a plain part of the same color). Set the
MeshPart's `Color` to white, because it multiplies the vertex colors. Roblox
reads a **glTF/GLB** file's vertex colors as sRGB too, but Blender writes them
as linear, so the colors come out darker and more saturated. Use FBX.

The FBX carries its textures inside it. Cameras and lights are left out, and
the other settings are Blender's FBX defaults. If you use **File > Export > FBX**
instead, set **Path Mode** to **Copy** and turn on the **Embed Textures** button
beside it.

To add the texture by hand,
use **Export Atlas PNG**, upload that image in Studio and set it as the
MeshPart's `TextureID`. After editing gradients, export again.

## Good to know

- Apply writes to the object's **active UV map** and replaces the UVs of the
  chosen faces. If you need an existing unwrap, add a second UV map first and
  make it active. The shared material then reads that new map.
- UVs are not recalculated when you move vertices. Apply again.
- Positions come from the base mesh. Modifiers are ignored.
- A face's color blends between its vertices. If **Offset** pushes part of a
  selection past an end of the gradient, vertices stop at the end, so faces that
  cross it shift slightly.
- Removing a gradient turns its faces gray until a new one takes the slot.
- Objects that share one mesh (linked duplicates) share its UVs.
- Blender's default view transform (AgX) shows colors differently from the ramp.
  Set **Render > Color Management > View Transform** to **Standard** to match.
- In a game engine, set the texture's wrap mode to **Clamp**. If gradients show
  banding or bleed into each other, turn off texture compression, and mipmaps
  too if needed. Roblox always compresses textures, so there use **Vertex Colors**.
- Each scene in a .blend file has its own atlas.
