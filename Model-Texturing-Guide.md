# File
**Resolution:** 512x512 pixels

**DPI:** 300

**Editing File Type:** PSD

**Output File Type:** PNG

# Maya UV Export
* Save UV Snapshot at **2048px**

_(We need it at this resolution so we have enough pixels to accurately mask out shapes)_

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

**Resolution:** 512

**Normal Orientation:** OpenGL

![SP_NewFile](https://user-images.githubusercontent.com/98629617/234791037-3cf9fb74-2c4f-4e2b-8af5-aad34e3e9820.png)

## Texturing in Substance Painter

Use the Polygon Fill Tool to fill in the base colours

![PolygonFillTool](https://github.com/paradroid001/TrashIsland/assets/98629617/2c525a3f-2481-42be-aed3-47dd27e50978)


## Generate Ambient Occlusion Map

![SP_AO](https://user-images.githubusercontent.com/98629617/234794927-4febc76d-61b7-4a6f-81cf-d12f4f6fee70.PNG)
* Create a Fill Layer
* Add a Black Mask to it
* Add a Generator to it
* Set the Generator to Ambient Occlusion
* Go to the Baking Menu
* Select Ambient Occlusion only
* Bake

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




