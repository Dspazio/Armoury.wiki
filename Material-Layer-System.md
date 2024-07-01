The Material Layer System in Armoury is the second most important feature. Used wisely it can deliver awesome quality level, maintaining a high degree of modularity:
![MLS01](https://github.com/Dspazio/Armoury/assets/33399699/f4ede806-3dc4-4928-b282-17c600bd0cc7)
![MLS02](https://github.com/Dspazio/Armoury/assets/33399699/3f13b98a-bb12-4603-84de-8d074d1c11d2)

I strongly recommend to read Epic's documentation first about [MLS](https://dev.epicgames.com/documentation/en-us/unreal-engine/using-material-layers-in-unreal-engine). Armoury has three kind of assets (base materials, layers and blends), along with a [data table](https://dev.epicgames.com/documentation/en-us/unreal-engine/data-driven-gameplay-elements-in-unreal-engine) and a [material parameter collection](https://docs.unrealengine.com/4.27/en-US/RenderingAndGraphics/Materials/ParameterCollections/) asset. The Weapon Inspector reads the data table to get the base materials needed for each pre-defined material family and ensure that barrels and grips, mags, etc.. gets the same family material. Then, via parameter collection, some parameters are set globally like base color or emissive color. Here, the Weapon Inspector randomized the base_color and accent_color to get this combo:
![GRIP_MAT_09](https://github.com/Dspazio/Armoury/assets/33399699/d032c932-2902-4235-b030-0d7ba821252a)
Each base material selected contains a set of layers and blends that conforms the final outlook.

![GRIP_MAT_01](https://github.com/Dspazio/Armoury/assets/33399699/8cd6f9fa-df64-4b3b-bf75-67f7a54e7498)

In this example, we only have a single texture parameter in the base material instance. Each skeletal mesh has its own base material instance with the unique normal map as single parameter. Then, in Layer Parameter tab you'll find the base material along with 3 layers. The background material (called base layer) needs to be parametrized with an unique MASK packed texture that contains data for being used in the other layers like curvature, AO, thickness.. - It also has a packed grunge texture for added realism, but this is a shared texture across all assets.

![GRIP_MAT_04](https://github.com/Dspazio/Armoury/assets/33399699/3ea65995-c20c-4a7c-a2b2-b65015e8df20)

Each layer is mixed via blend assets that have its own parameters called IDs. Each ID represent a subpart of the skeletal mesh. In this example, ID2 is the dotted plastic cover in the grip. Note that you can mix gradually one or more IDs. 

![GRIP_MAT_02](https://github.com/Dspazio/Armoury/assets/33399699/b0556b79-382f-4c0c-8bed-d91c296fc539)

Now if I change the layer asset with another layer asset like plastic grainy (and setting up a parameter called "custom color" that overrides the Material Parameter Collection):

![GRIP_MAT_05](https://github.com/Dspazio/Armoury/assets/33399699/09621410-a9e1-4179-8965-2495b5cd6828)

TIP: Each layer adds a certain amount of shader complexity. Here you can see the difference between 4 layers and just 2:

![GRIP_MAT_06](https://github.com/Dspazio/Armoury/assets/33399699/70400b8e-b83c-4bd9-aefe-53cc8d863379)
![GRIP_MAT_07](https://github.com/Dspazio/Armoury/assets/33399699/96767866-678a-4400-a893-b4df0d152d3b)

Note that the red squares are the decal material slot (that also can be optimized setting up a "masked" mode instead of translucent)

Each skeletal mesh can contains one or more material slots, and just the main one is actually using MLS, but this doesn't mean that you need MLS for that slot. I've included a family of subsurfaced materials to simulate 3d printed parts, and you can put it on the main slot, or just do your own material! use the unique textures and you're good to go!

![GRIP_MAT_08](https://github.com/Dspazio/Armoury/assets/33399699/f75e8c83-4638-4579-a32e-8cb241635f42)

There are other materials like the optics and reticles that uses some clever bump offset to simulate the depth effect:

![Sight_04](https://github.com/Dspazio/Armoury/assets/33399699/19ee4237-f698-4042-a74b-1ec9718d24b1)



Summarizing:

* MLS is a powefull system to give each weapon part an unique outlook
* its a modular system. The layers can be swapped as they don't contain any unique textures
* There are two unique textures per material: the base material that holds the unique normal texture and the base layer that holds the unique mask layer. Each unique texture has the name of the correlated mesh.
* Disabling layers has impact in performance, so use each layer wisely.

Resources:

* [Material Layering Systems in Unreal; What are they? And why you should use them? | #SDC23](https://youtu.be/SAr7oPKsgLE?si=pBsO5fTgZCXvSwKa)
* [Using Material Layers in Unreal Engine](https://dev.epicgames.com/documentation/en-us/unreal-engine/using-material-layers-in-unreal-engine)











