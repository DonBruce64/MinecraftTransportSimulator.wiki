So you want your pack to be in the newest fanciest version? You got to the right place.

## 1. Step One

Since 1.21.1 runs on NeoForge, you need to add a new type of mods.toml file to your preexisting META-INF folder.
Download neoforge.mods.toml and put it right next to the normal mods.toml file.
[neoforge.mods.toml.zip](https://github.com/user-attachments/files/25589665/neoforge.mods.toml.zip)
Note: This will NOT impair older versions so you can load the pack perfectly fine in versions below 1.21. 

Just remember to **ENTER THE CORRECT VALUES** such as version number, pack id etc. just like in `mods.toml`! The provided file is the default OCP toml!


<img width="241" height="211" alt="image" src="https://github.com/user-attachments/assets/fca82b0a-4acb-4008-a22d-7c85f85ceb2b" />

## 2. Step Two
Usually, adding the .toml file is enough to make your pack compatible. 
HOWEVER, IF you used data driven crafting recipes OUTSIDE of the IV system, meaning items that can be crafted in the normal crafting bench for example, there's an extra step to complete:

You need to go to the "data" folder duplicate your "recipes" folder and rename it to "recipe" without the s. 

<img width="241" height="138" alt="image" src="https://github.com/user-attachments/assets/b72e734b-29e1-4da7-bf11-39b24b8950f3" />

After creating the folder, you need to replace all forge:tags/item (in case you used them) with c: instead, as seen below.

<img width="261" height="53" alt="adwadwadw" src="https://github.com/user-attachments/assets/df496004-ab0d-430a-84cf-1bf41c8a6dc8" />

`minecraft: item_id` and `mts:packid.itemid` remain unaffected.

You can use a generative AI to assist you in this task.

## 3. Step Three
There is no step three. You're done. 