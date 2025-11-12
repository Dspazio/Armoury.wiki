This workflow is available from V3 update. It will create a single Skeletal mesh in CONTENT/ARMOURY/BAKED_SKMESH folder.

* Open the map called "Weapon_Factory" in MAPS folder. You'll notice that a widget blueprint called "Baker tool" will open automatically. This is needed to bake the mesh.
* Craft your own weapon
* Export using "BAKE TO SINGLE MESH" Button

![alt](https://github.com/user-attachments/assets/35374ebf-7139-44e2-a76e-c28fb7faaccd)

* After export, PIE stops and a short burst of progress bars, you can close the opened widget and go to CONTENT/ARMOURY/BAKED_SKMESH using the content browser.
* You'll find the baked weapon named: Weapon_SK_(RANDOM SEQUENCE). In order to save the skeleton, just "right-click" on it, select SKELETON - CREATE, and you'll have the skeleton asset on the same folder. 

![alt](https://github.com/user-attachments/assets/1cffd62f-c2b4-4d21-8414-55758b905723)

*## IF you have purchased MAGIC MERGE plugin, you can reduce the material slot count and drawcalls just collapsing all materials that shares the same domain using the MERGE MESH SECTION - Bake Materials option:

[![alt](url)](https://github.com/user-attachments/assets/c991e4f3-968a-4d49-a384-c618695917e8)

In this example, I've got rid of those material slots because they're other than "opaque" (maked / translucents).
Note that I'm baking at 8k to get the best quality. You can later reduce the texture size to something more manageable like 4k or 2k. This process is analog to subsamping when baking texture maps.

![alt](https://github.com/user-attachments/assets/dcd5f2d3-dcf3-41b3-a3a0-d0b8fe4958d0)

As you can see, you'll end with a simple PBR material and a single Skeletal mesh with the best shader complexity possible. Exporting these assets to another engine or DCC is trivial from there.

NOTE: If you find that some colors change in the baked material, just "RECOMPILE SHADERS ALL" before try again.








