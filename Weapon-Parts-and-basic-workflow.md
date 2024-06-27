The main component of Armoury are the weapon parts. Each part is a skeletal mesh that includes a skeleton and a physical asset. Each button and subpart is rigged, meaning that you can animate each piece like the trigger, sight buttons, latches, folding stock, etc..
The root bone is the origin of the mesh and serves as hook poin, and should be the grabbing point in the grip meshes.

Lets see an example:

![Sight_01](https://github.com/Dspazio/Armoury/assets/33399699/2c220103-086b-488e-9a3f-cb7227582563)

***


SK_Sight_01 has 7 bones:

* root bone as the connection point with a picatinny rail
* latch bone to control the latch in case you want to animate it
* 6 additional bones rigged to each button.

Suppressor only has a single root bone that should be the connection point.
To summarize, each part contains its own skeleton rigged to moving parts.

Now that we have an overview about the parts, we can proceed to the basic workflow consisting on creating your own weapon. Lets consider this flowchart that describes the hierarchy of how the parts should be connected. 

![flowchart](https://github.com/Dspazio/Armoury/assets/33399699/f2ead269-e017-40da-af13-3f5aa2979eb6)

Please note that these are "soft" rules, so nothing prevents you to socket anything with any other part if you like. The easy way to craft your weapon is just to create a blueprint that contains simply the skeletal meshes, socketed to the bones with "_socket" suffix and following the chart. During the updates, more charts will be added to let you know how these parts should work.


