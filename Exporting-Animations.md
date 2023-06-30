# Exporting The Rig
## Step 1
Make sure that there are absolutely **0** frames of animation on the rig. Export All from Maya. Ensure that Animation, and all constraints are ticked in the FBX export settings. Ensure that Bake animation is unticked in the FBX export settings. If this is not on, then the bones will not be able to move the skin. 
## Step 2
After exporting all, import your new fbx into a new scene. Move the very first bone in the hierarchy (NOT THE GROUP) to be the top of the outliner, ensuring that all of the other bones have come with it. Ensure that all elements in your scene are necessary(delete anything unnecessary).
## Step 3
Export All from this new scene again. Export over your previous file. The rig should be ready to export to Unity.
# Exporting Animations
## Step 1
Set your timeline to match up with the length of the animation so that you will not have extra frames. Go to Windows>General Editors>Namespace editor. Delete the rig's reference namespace (e.g: CRE301_Character_rig_V2.3.7) and merge to root.
## Step 2
Type in the MEL bar at the bottom of Maya "SelectAllJoints" and press enter. This will select every single joint in the scene. Go to edit>keys>bake simulation. <B>DO NOT SAVE YOUR SCENE AFTER BAKING. YOU WILL NOT BE ABLE TO CONTROL THE RIG ANYMORE.</B> This should bake a keyframe to every bone selected at every frame in the timeline. Go through your timeline and make sure that nothing is broken when doing this.
## Step 3
Ensure that all of the joint names align with the joint names in your rig (this can be a problem when it comes to references). Select all of your joints (only your joints e.g. "SelectAllJoints"), and Export Selection. Name your new export YourRig'sName "@" YourAnimation'sName eg: PlayerRig@Idle as an FBX file. Ensure that animation is ticked and that bake animation is not ticked. 

Note this error message will appear, disregard it.
![](https://cdn.discordapp.com/attachments/1014117577351495750/1124274056355655710/image.png)
## Step 4
Import your new export into a new scene in Maya. Reset your timeline to only include your baked animation. Ensure that the top-most joint is the top-most thing in the outliner by taking it out of the Group (e.g. Root_Jnt as indicated by the purple joint icons). Delete Anything unnecessary from this file. Export All as FBX file, ensuring that animation is ticked (ensure that lights and camera are unticked). Export over your previous export. 
## Importing to Unity
This is for if the rig is a humanoid rig.<br/>
Bring your newly exported rig into Unity, go to the Rig section, and set it to humanoid. Then set Copy from other Humanoid. Bring in the rig's avatar for it and your animation should be ready to play on the rig.

## Reference
These export standards are based on the second method displayed in this video [Exporting Video](https://www.youtube.com/watch?v=4WsqAlMDpTQ)