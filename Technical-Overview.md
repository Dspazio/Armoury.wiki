One of the best features in Armoury relies in its simplicity. One could say that its a _"pack of meshes and materials that conforms a sci-fi weapon"_ and would be esentially well headed. But if you're willing to scratch in its surface, you'll find some creative ways to customize your experience. 

Being a beginer shouldn't be a problem to take advantage of this product, but first, lets discuss some technical requirements to set a solid ground and help you understand what Armoury is and what not.

Since the project relies (in part) on UE material layer system (MLS), you can expect that the management of these materials included are slightly more complex than a simple PBR shader. Of course you can just use the provided materials without going deeper, but you'll find that investing some time knowing how the system works will be rewarding in the long run.

Also, using MLS can add some overhead in the shader complexity. Look at this image:

<img src="https://github.com/Dspazio/Armoury/blob/main/Shader_Complexity.jpg" width=500 height=240>

As you can see, some areas start to look in the GPU hungry area. This is the maximun quality you can get

