One of the best features in Armoury relies in its simplicity. One could say that its a _"pack of meshes and materials that conforms a sci-fi weapon"_ and would be esentially well headed. But if you're willing to scratch in its surface, you'll find some creative ways to customize your experience. 

Being a beginner should not hinder you from benefiting from Armoury. However, let's first address some technical requirements to establish a solid foundation and help you comprehend what Armoury is and what it is not.

What Armoury is:

* A resource to craft multiple sci-fi themed weapons with focus on AA - AAA quality (Like the ones you find on The Finals, Starfield, Star citizen..) inspired by great concept artists like [Alex Senechal](https://www.instagram.com/alex_senechal/)
* With each update, new parts, weapon categories, animations and materials will be added, expanding the potential combinations due to its modular nature
* Updates will be included for free, forever! (in Full version)

What Armoury is not:

* Weapon inner parts aren't modeled. If you're looking for extreme realism like Escape from Tarkov or similar, this is not your product.
* It doesn't include real life, existing stuff or brands.
* It is not designed for stylized or pixel art styles.
* It is debloated of elements like sounds and VFXs, particles or other systems. There are excellents packs that contains those elements and they make a great job. This also helps me keep the price affordable for the vast majority of developers and hobbists.


Since the project relies (in part) on UE material layer system (MLS), you can expect that the management of these materials included are slightly more complex than a simple PBR shader. Of course you can just use the provided materials without going deeper, but you'll find that investing some time knowing how the system works will be rewarding in the long run.

Also, using MLS can add some overhead in the shader complexity. Look at these images
***
<img src="https://github.com/Dspazio/Armoury/blob/main/hold.jpg" width=512 height=512>
<img src="https://github.com/Dspazio/Armoury/blob/main/aim.jpg" width=512 height=512>

***

This level of quality should be used sparsely. An example would be the player's weapon in a FPS. 
This is another randomly generated weapon at high quality level and a "baked" one

***

<img src="https://github.com/Dspazio/Armoury/blob/main/Shader_Complexity.jpg" width=500 height=240>
<img src="https://github.com/Dspazio/Armoury/blob/main/Shader_Complexity_2.jpg" width=500 height=240>

***

In the first picture you can see some areas that start to look GPU hungry. 
If you "bake" the weapon (convert in static actor, then simplify the materials) , shader complexity is drastically reduced
This baked model should be used as static assets, environment props or simply the weapon holded by other characters.

There are a lot of strategies (like disabling layers, reduce MIP levels) that you can implement for relax shader complexity and memory footprint and maintain an outstanding visual quality. We will discuss this further in the MLS section. Suffice to say that you can adapt the quality level to your performance requirements without much hassle, but keep in mind that Armoury put visuals FIRST, and you'll need some GPU punch to work efficiently. Also you can expect that the updates can bring performance tweaks.

On this subject, pairing Armoury with [Magic Merge](https://www.fab.com/listings/42c1549d-2c58-4c33-9027-1de00c184d9e) to reduce material slots is a powerful combo that let you improve even further the shader cost of the mesh.

I've not mentioned polycount yet. But dont worry about it. A fully equipped weapon rakes in around 30k tris.

In summary: **the recommended GPU that you should have to enjoy Armoury is any Nvidia or AMD GPU with 6 GBs of ram or more (like rtx 3060 or similar).** 
It will work on weaker cards. However, this is a reasonable expectation considering you are using Unreal Engine 5.6 for a project targeting AA/AAA visual quality.

Also, there are some aspects of the engine that you should be familiarised with like

* Basic material understandment
* Blueprints at a basic level
* Sockets management

Hand animations utilize the default FPS arm skeleton included in the UE5 FPS template, while parts animations employ individual skeletons for each piece.

Resources:

[Material Layering Systems in Unreal; What are they? And why you should use them? | #SDC23](https://youtu.be/SAr7oPKsgLE?si=pBsO5fTgZCXvSwKa)
[Using Material Layers in Unreal Engine](https://dev.epicgames.com/documentation/en-us/unreal-engine/using-material-layers-in-unreal-engine)




