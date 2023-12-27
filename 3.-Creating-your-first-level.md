# __**BEFORE CREATING A LEVEL**__

Do open any of the levels in the framework so see how they are composed, I highly suggest to keep the prebuilt levels to use them as reference.

![image](https://github.com/GateteVerde/Gatete-Mario-Engine-9/assets/15959989/1fc0d6fe-c0f3-4212-954e-1f4b8780ec75)


# __**STARTING BUILDING YOUR LEVEL**__
![image](https://github.com/GateteVerde/Gatete-Mario-Engine-9/assets/15959989/c7f302da-1fec-48cd-865f-b8e8bb9b7e22)

## __**SETTING UP THE ROOM WIDTH AND HEIGHT**__
Open up the room and then open the inspector tab next to the resource tree and you should see this

![image](https://github.com/GateteVerde/Gatete-Mario-Engine-9/assets/15959989/771c9009-3c59-44de-a7c9-26cc2a2295f5)

Here you can set up the name of the room, the width/height of it. 
Do not touch the views as the game creates them automatically when the room loads.

## __**LAYERS**__
![image](https://github.com/GateteVerde/Gatete-Mario-Engine-9/assets/15959989/6b3d128d-c11d-45fa-9acc-e844adaf5992)

### __**GUI Layer**__
This layer must remain locked as it is used to place gameplay related objects such as the HUD and Transition objects.

### __**Main Layer**__
This is the layer you have to use to place objects, the level control object must be placed in this layer.

### __**Tileset Layers**__
This layers is where you have to place up the tiles your level will use, there's 4 different layers to use which I'll explain now:

* Tileset
* Tileset_Decor
* Tileset_Platform_Foreground
* Tileset_Platform_Background

**Tileset** is used for the floor, walls and ceilings. If you want to add semisolid platforms, do make use of **Tileset_Platform_Background** and add the finishing touches on the **Tileset_Platform_Foreground** layer.

**Tileset_Decor** is used for the decorations. Such as bushes, hills, etc.

### __**Background Layers**__

Backgrounds go in this layer, you can add a max of 3 backgrounds (or more if you edit the levelcontrol object) per layer.

**Background_0** is the main background, use **Background_1** or **Background_2** for extra background decorations. If you wish, you can apply a effect into the background at the inspector window.

### __**Foreground Layers**__
Two extra layers can be applied to the room, refer to the info found in the following objects to see how to set them up:

* obj_tilelayermanager
* obj_tilelayermanager_front