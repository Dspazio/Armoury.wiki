### NOTE: This workflow is deprecated. Getting a static mesh from a baked skeletal mesh is trivial, so this method only works on older Armoury versions

This is the workflow for those who want to get a static, performant version of a weapon created via Weapon Inspector. Everything but the current Material Parameter Collection values will be kept, but I'm working on refine this workflow and add more functionality in the near future.

Lets start getting something you like: The mighty MA 76:

![image](https://github.com/Dspazio/Armoury/assets/33399699/6b48e03b-365b-416b-be2f-5cc7950ca0df)

1. Press "RESET POSITION"

![image](https://github.com/Dspazio/Armoury/assets/33399699/1a38422f-2d77-49d4-8744-11387e496a50)

2. Now the rotations are zeroed, detach the player controller from the simulation and go into editor, Actor, "Convert BP_Weapon to Static Mesh"

![image](https://github.com/Dspazio/Armoury/assets/33399699/128e4f71-d28f-4d6e-b9b7-79f842bc41d6)

3. Write a name, choose a folder and you'll get an exact copy of that result, but static. 

![image](https://github.com/Dspazio/Armoury/assets/33399699/957dbeae-c96c-4a96-b3c2-6ba1debe58af)

Note that you get the same material slots from the pieces. So we ideally want it to get reduced. Note also that the colors change because defaults in the Material Parameter Collection are being used, so you'll need to review these parameters before bake the materials. Now I'll change the MPC to other colors to show that:

![image](https://github.com/Dspazio/Armoury/assets/33399699/12c53d4f-0ccd-44fb-bf4e-5b48e0a9f3e4)

4. Drop the mesh on the current level, select it and go to "Merge Actor Settings"

![image](https://github.com/Dspazio/Armoury/assets/33399699/d1107a0a-d6f5-4573-b707-81ca43794d26)

5. Select these settings to merge all materials and keep an opacity map that will be used by decals. You can bake using opaque blend mode but you'll need to edit the mesh (i.e. using the static mesh editor feature) to get rid of these floaters. Also, feel free to select the texture size you want!
Then press "MERGE ACTOR", select a folder and write a name.

![image](https://github.com/Dspazio/Armoury/assets/33399699/9482b13f-409a-4f38-a784-ab18a25ff2d6)

NOTE: If you are still getting different colors than the prensents in Material Collection Parameter asset, then you'll need to recompile all shaders first via console command: `RecompileShaders all`

6. Now, open that mesh again because we need a final tweak! Copy the texture in OpacityTexture global parameter section to OpacityMaskTexture. You'll get the decals working.

![image](https://github.com/Dspazio/Armoury/assets/33399699/051e51c9-4f42-406a-8147-d7aa53e4d994)

7. You should get a super-optimized static mesh. Enjoy!

![image](https://github.com/Dspazio/Armoury/assets/33399699/bd5ba486-1cc8-479a-bea7-7fcec0fb5fd0)

Note: If you start from a manual work (building your own blueprint, be sure to reset any transform before bake in static mesh. Then you can proceed from step 4
