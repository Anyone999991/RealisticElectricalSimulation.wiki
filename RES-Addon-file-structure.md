# File structure of the RES Addon:
This guide is for Bean, Cheese and Me

***

1. General info
2. Models
3. Materials

***
## 1. General info:
If you want to add something to the addon, send me a ZIP or RAR file with the correct filepath and your additions. I will add it to the Addon.

I might make a Folder here on the Github for easier file transfer, but I'm not sure if it would ACTUALLY be easier (and im kind of too lazy anyways).

***

RES ADDON FILEPATH:

```
Addon Folder
\_models
|\_res
| \_props
|  \_ <props/subfolders>  <--props go here or into subfolders
|
\_materials
 \_models
  \_res
   \_ <vmt files>  <--vmt files go here
   \_ <vtf folders>
    \_ <vtf files>  <--vtf files go here
```

## 2. [Models](https://developer.valvesoftware.com/wiki/Model):
Generally, the model filepath is `models/res/props/<subfolder or your model name>`. When compiling the prop, you don't need to include the `models/` part.

Please DO include it in the ZIP/RAR you send me. (ex. below)

![image](https://user-images.githubusercontent.com/62453365/153939077-f22dd6b0-d32e-43a4-966a-e43080ded65b.png)

* Before making a model, ask if somebody else is already making, or planning on making, one.
* When making, or planning on making multiple models of one type, consider creating a subfolder for them.
* Your model should only utilize textures from Proppertextures, or this addon.
* Your model should not share a name with an existing model.
* Your model should fit the style/scaling of the other models. The scale may not always fit the real-life object, so check please.

Info about model stuffs:

* [Modeling info main page](https://developer.valvesoftware.com/wiki/Category:Modeling)
* [QC files](https://developer.valvesoftware.com/wiki/QC)
* [Collision models this doesn't really help with blender but anyway](https://developer.valvesoftware.com/wiki/Collision_mesh)

## 3. [Materials](https://developer.valvesoftware.com/wiki/Creating_a_Material):

**ALL** material VMT files should be placed in `materials/models/res/<vmt name>`!

**ALL** material VTF files should be placed in `materials/models/res/<subfolder>/<vtf name>`!

`materials/` refers to the game's material folder.

* When making material color variations, consider creating a white version of the base texture, and using the VMT files to color them. 