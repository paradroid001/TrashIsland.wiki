# File
**Resolution:** 512x512 pixels

**DPI:** 300

**Editing File Type:** PSD

**Output File Type:** PNG

# Maya UV Export
* Save UV Snapshot at **2048px**

# Colour Palette
Use as a reference/guide
![Rubbish_Palette](https://github.com/paradroid001/TrashIsland/assets/98629617/b8765303-bda4-450e-8bae-3809b6ef88c9)

# Texture Painting
* Open in your preferred painting software (Photoshop, CSP, etc.)
* Mask areas out using the UV wireframe
* Thicken the mask area by a few pixels so there aren't any seams
* Fill in base colours
* Paint lines or details as required
* Add gradients to areas that need definition or more character. Use a similar colour to the one in the base colour, set it to multiply and adjust the opacity so it doesn't contrast too much

# Substance Painter

## Creating a New File

**Template:** PBR Metallic Alpha-Blend

**Resolution:** 2048px (we'll shrink this to 512px for the game assets)

**Normal Orientation:** OpenGL

![image](https://github.com/paradroid001/TrashIsland/assets/98629617/d17632fc-6e73-486e-ab7b-db6f2c00a1a2)

## Texturing in Substance Painter

Use the Polygon Fill Tool to fill in the base colours

![PolygonFillTool](https://github.com/paradroid001/TrashIsland/assets/98629617/2c525a3f-2481-42be-aed3-47dd27e50978)

Turn pen pressure OFF and paint details, paying attention to make the edges distinct. You want the shapes to be recognisable in their Base Colour form.
![image](https://github.com/paradroid001/TrashIsland/assets/98629617/9f658587-faee-4f05-a75d-e5f0dda07d63)


## Exporting Textures from Substance
Duplicate the "Unity Universal Render Pipeline Specular & Metallic" Export Template, remove everything except for the Albedo Transparency and export. You should end up with a basic diffuse map ready to go into Unity and be applied to a material!
![DiffuseOnlyExport](https://github.com/paradroid001/TrashIsland/assets/98629617/432bc26f-bf6a-48eb-bc11-2f354984c12c)

(Not Necessary)Make an Ambient Occlusion output map (how to do that: https://www.youtube.com/watch?v=yQTnYLNt6R4&ab_channel=Oblee)
Export the textures
![SP_Export](https://user-images.githubusercontent.com/98629617/234802535-c70eb5fc-8a0f-47b7-81d8-4ceecda834e7.PNG)


## Merging Texture Maps

Take the Albedo and AO maps and set the AO to a Multiply blend mode over the base colour

![CSP_Layers](https://user-images.githubusercontent.com/98629617/234802686-64073826-ab68-48d5-bb23-cec1b72e1672.PNG)


# Unity Import Settings
Set compression to None

![image](https://user-images.githubusercontent.com/98629617/234803861-772c00b1-fbe5-43ce-be12-9aceb05e7b6c.png)

# Making a Texture Atlas
For small misc items it can be more efficient to have them share a texture rather than have individual textures for all of them.

1. For the trash models which are all located in the same Maya scene, I lined up their UVs along the UV grid, making sure they were all within the bounds of each square and were not overlapping.

![image](https://github.com/paradroid001/TrashIsland/assets/98629617/0dddbeb2-d0ab-4ad2-881d-21c534dd7549)

2. I then shrunk them down into the same UV space.

![image](https://github.com/paradroid001/TrashIsland/assets/98629617/b95b49ec-e90e-43f2-9bb9-f34692218b3a)

3. I exported all the models as a single FBX and opened it in Substance Painter with 4k resolution.

4. I then textured them using the techniques above and exported the diffuse map.

![ALL TRASH_lambert1_AlbedoTransparency](https://github.com/paradroid001/TrashIsland/assets/98629617/811347ff-b9b4-4cf9-a1ab-ac593e0c53fd)

5. In Unity I made a material with the texture on it, selected all the trash models and applied that material to it.

It just works :) 



