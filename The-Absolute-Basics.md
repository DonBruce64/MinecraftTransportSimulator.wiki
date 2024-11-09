~_"I want to make a Pack for MTS!"_, 

said the unsuspecting user, full of glee and optimism, not yet aware of the horrors that lie ahead...

## BASICS

You do **NOT** need to know Java in order to make a Pack for MTS!
What do DO need is the following:
- any **text editing program**, recommended are `Notepad++` for Windows & [BBedit](https://www.barebones.com/products/bbedit) for Apple devices
- a **3D modelling program** such as [Blender](https://www.blender.org/download/) or [Blockbench](https://www.blockbench.net)
  - `Blender` is a powerful software but the learning curve is very steep. Better for less blocky cars and more realistic shapes.
  - `Blockbench` is very user friendly and perfect for minecrafty vehicles. Also great for texturing your model. Recommended for beginners.
- an **Image editor** such as [Kleki](https://kleki.com), `Paint.net`, `Photoshop`, `Gimp`, or directly in the modelling program, if supported

Optional:
- a sound editing program such as [Audacity](https://www.audacityteam.org/)
- a sound recording program like `[placeholder]` for windows or [Audio Hijack](svsrvs) for Apple devices.

## STEP 1 - Understanding File Structure
Great, you have all your tools ready? Let's dive in!

What is important is that you do not start from scratch! Thats called Masochism and we don't want even more masochists among us.

You are going to download the [Official Content Pack](https://www.curseforge.com/minecraft/mc-mods/transport-simulator-official-vehicle-set) first. The file comes in a .jar format, all the interesting stuff is inside! If you're on Windows, use `WinRar` to extract its contents, if you're on Apple, you need to use [The Unarchiver](https://theunarchiver.com).

After extracting, you're gonna see a lot of folders filed away in even more folders. Don't worry if it feels overwhelming at first, that's normal for weak individuals like you ;)

The folder that we are going to focus on is the `assets/mtsofficialpack` folder.
Inside it there are:
- `jsondefs` - this is where all the fancy code is!
- `models` - this is only for Java-models, aka. for items that use a 3D model instead of a 2D Image when you hold it in your hand.
- `objmodels` - the real model folder where all 3D models are in (vehicles, decor, bullets, parts etc.)
- `packdefinition.json` - this is what gives your pack an identity, although that's not important right now
- `sounds` - here are all the sounds the pack will use. The format **has** to be in .ogg!
- `textures` -  as the name implies, this is where all the textures go.

In each folder apart from `sounds` & `models`, there are subcategories that split the selected asset into the respective category:

The subcategories are:
- `bullets` - Code, textures and models for any projectiles shot by guns, aka. bullets. The OCP author Mr.Mulle has also put all particle textures into the `textures/bullets` folder. This is NOT required, you can also make a separate `textures/particles` folder. More on that later.
- `decors` - Code, textures and models for any immobile object you place down such as fuel pumps, beacons, traffic cones etc.
- `instruments` - Code for instruments behaviour
- `items` - This one is a bit more complicated. 
  - `jsondefs/items` governs the code for any edible or usable item that is solely an item, like the wrench, repair packs, food or crafting materials.
  - `textures/items` has another set of subcategories that ONLY governs the item ICON. This is where you put your 2D Images representing the respective vehicle, item, decor etc.
- `parts` - Code, textures and models for any separate part such as wheels, engines, guns, crate, seat etc.
- `poles` - code, textures and models for anything related to traffic lights, signs and poles itself. They follow their own logic, that's why they're not in `decor`
- `vehicles` - code, textures and models for vehicles, the stars of the show and the thing that makes MTS MTS.

For more advanced info on file structure, head to [Pack Making General File Structure](https://github.com/DonBruce64/MinecraftTransportSimulator/wiki/Pack-Making-General-File-Structure)

## STEP 2 - Setting up Devmode
Before we get to code, we must set up the proper environment.

Head to `mtsconfig.json` in your Minecraft config folder and look for an entry called `"devMode"`.
Delete `"false"` and write `"true"` and save the document.

Start Minecraft, place a vehicle, sit in it, right click with a wrench. A new GUI will pop up.
You will press `"Export Pack"`. 

In your Minecraft folder, a new folder called `"mts_dev"` will appear. If not, create a folder, name it `"mts_dev"` and hit `"Export Pack"` again.

You will now find all the .json files (the code) of OCP in a folder titled `mtsofficialpack`.
The file structure is the same like in the exported .jar.

Any coding should be done with the .json from the `mts_dev` folder because that allows us to immediately import any changes to the code _without closing or restarting minecraft_. 
This saves us a ton of time and pain!
We want to work with just OCP now, so leave the folder name unchanged and keep it in mts_dev!

Head back to Minecraft, go to settings>controls and look for "mts dev hotkey". Assign a key of your choice, this will be used later to import code with the press of a button.

IMPORTANT! Devmode allows us to import changed codes without any issues, but we can't import assets like new or changed textures / models the same way. Thats why for changes that require new assets to take place, you need to recompile your extracted assets. More on that later.

## STEP 3 - First Tweaks
It is advised to, before jumping straight to making your own pack, practice a little within OCP in order to get used to how one generally develops content for MTS.

### Changing a Texture
Lets start simple and change the the texture of OCPs wooden crate.

First, you need to locate the crate textures. A crate is a part and since we're looking for a texture, you need to go to assets/mtsofficialpack/textures/parts`.
Pick the `crate.png` texture and modify it in the image editor of your choice. You could draw a big X on it for example.

Save the texture and replace the original with it. Thats it! 


### Adding a custom vehicle texture

In order to add a NEW vehicle texture, we're going to have to mess with both code and textures. To make it easier, you could import a vehicle model, `fordmustang69.obj` and one of its textures, `fordmustang69_red` into Blockbench for example.
Select all model objects, right click, texture > fordmustang69_red.png.

You may now mess around by painting on the model or squiggling around in the texture sheet itself. 
For now, vandalising it with random lines and shapes will do.

Save the texture but change the suffix to something else so the vehicle name stays the same. You could call the new texture `fordmustang69_ugly`.

Make sure the texture is in the right place.

Open `fordmustang69.json` from the `mts_dev` folder and look for `"definitions":`-component.

Add another entry that references your new texture.
When you're done, check the solution below. It should look something like this:
<details>
  <summary>Spoiler!</summary>
  
  ```json
{
      "subName": "_ugly",
      "name": "Ugly Ford Mustang",
      "extraMaterialLists": [
        [
          "minecraft:diamond:1",
        ]
      ]
    }
```
</details>

For more in-depth info on the "definitions" component, head to [JSON Definitions](https://github.com/DonBruce64/MinecraftTransportSimulator/wiki/Pack-Making-JSON-Definitions)

Make sure your commas are right! The last block of a section is never allowed to have a comma or else the code won't parse!
```json
"Section": [
   {...},
   {...},
   {...},
   {...}   <- last block must be comma free!
]
```

Copy the modified `fordmustang69.json` file from `mts_dev` and head back to your extracted OCP assets.
Paste it into the correct folder and replace the old file.

### Recompilation

- For Windows: If you used `WinRar` to assess the jar, all you need to do to save the changes made and hit "yes i want to update the file in the archive".

- For Apple: For apple devices, recompiling a pack back into a .jar is a bit more complex but still pretty straight forward. Go back in the extracted OCP until you see the following files: `vingette.png`, `assets`, `data`(1.16 only), `mtsofficialpack`, `pack.mcmeta` and `META-INF`.
Select all of the files at once, right click and press `compress`.
You will now have a .zip file.
Chance .zip to .jar, hit enter and confirm new suffix. Change your .jars name back to its original or pick a new name.


Run Minecraft again and if everything went right, you should now have successfully changed the crates appearance and added your own custom paint job to the game!

## STEP 4 - IN PROGRESS 👹 

