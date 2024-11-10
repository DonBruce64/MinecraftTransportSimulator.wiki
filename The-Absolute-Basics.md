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

What is important is that you do not start from scratch! Thats called Masochism!

You are going to download the [Official Content Pack](https://www.curseforge.com/minecraft/mc-mods/transport-simulator-official-vehicle-set) first. The file comes in a .jar format, all the interesting stuff is inside! If you're on Windows, use `WinRar` to simply access its contents, if you're on Apple, you need to extract the assets using [The Unarchiver](https://theunarchiver.com).

After opening / extracting, you're gonna see a lot of folders filed away in even more folders. Don't worry if it feels overwhelming at first, that's normal for aspiring pack authors like you ;)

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

First, you need to locate the crate textures. A crate is a part and since we're looking for a texture, you need to go to `assets/mtsofficialpack/textures/parts`.
Pick the `crate.png` texture and modify it in the image editor of your choice. You could draw a big X on it for example.

Save the texture and replace the original with it. Thats it! 


### Adding a custom vehicle texture

In order to add a NEW vehicle texture, we're going to have to mess with both code AND textures! To make it easier, you could import a vehicle model, `fordmustang69.obj` and one of its textures, `fordmustang69_red` into Blockbench for example.
Select all model objects, right click, texture > fordmustang69_red.png.

You may now mess around by painting on the model or squiggling around in the texture sheet itself. 
For now, vandalising it with random lines and shapes will do.

Save the texture but change the suffix to something else so the vehicle name stays the same. You could call the new texture `fordmustang69_ugly`.

Make sure to put the texture into the right place. -> `assets/mtsofficialpack/textures/vehicles`

Now we get to coding! In the `mts_dev` folder, head to `mtsofficialpack/vehicles` and look for `fordmustang69.json`.
Open it with `Notpad++` or `BBedit` and search for the `"definitions":[...]`-component.

Take a look at the way variants are listed and then try to add another entry that references your new texture.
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
In this case, the diamond is just a placeholder recipe and isn't required.

For more in-depth info on the "definitions" component, head to [JSON Definitions](https://github.com/DonBruce64/MinecraftTransportSimulator/wiki/Pack-Making-JSON-Definitions)

Also make sure your commas are right! The last block of a section is never allowed to have a comma or else the code won't parse!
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
The path is `assets/mtsofficialpack/jsondefs/vehicles`

### Recompilation

- For Windows: If you used `WinRar` to assess the jar, all you need to do to save the changes made and hit "yes i want to update the file in the archive".

- For Apple: For apple devices, recompiling a pack back into a .jar is a bit more complex but still pretty straight forward. Go back in the extracted OCP until you see the following files: `vingette.png`, `assets`, `data`(1.16 only), `mtsofficialpack`, `pack.mcmeta` and `META-INF`.
Select all of the files at once, right click and press `compress`.
You will now have a .zip file.
Chance .zip to .jar, hit enter and confirm new suffix. Change your .jars name back to its original or pick a new name.


Run Minecraft again and if everything went right, you should now have successfully changed the crates appearance and added your own custom paint job to the game!

## STEP 4 - Item Icons
As you may have noticed, while your new fancy Mustang paintjob made it into the game perfectly fine, its item texture is a weird purple-black checker box!

This is because we didn't make an item icon yet. The game is trying to find an icon with the same name as your new texture, but is unsuccessful, therefore it returns the purple-black checker box, aka. the missing-texture icon.

Let's fix this issue. In the OCP assets, we are going to go to where all item icons are located. The path is `assets/mtsofficialpack/textures/items/vehicles` 

Once you're there, you will see that all the vehicle icons are downscaled images of the respective vehicle itself. There are no rules of how one wants to approach item icons, as they are simple .png images. In theory you could draw your own icon, have text on it or even use a pixelated image of former US President Barack Obama!

In OCPs case and for most other packs however, displaying the vehicle itself is the most common method. The item icons are not allowed to have a non 2-squared resolution, meaning you will have to stick to 16x16, 32x32, 64x64, 128x128 etc. 32x32 and 64x64 are the most commonly used resolutions.

### Taking the screenshot
The best way to get a clean screenshot is by taking it within your 3D modelling program.
Import the vehicles model, in this case `fordmustang69.obj` and its new texture `fordmustang69_ugly.png`.

Apply the texture to the model, then orient the model in a way that roughly resembles the orientation of the preexisting item icons.
As this is for educational purposes, it doesn't have to be perfect.

Take a screenshot of the model (In Blockbench its ctrl+p) and save it in downloads.
Converting the screenshot into a proper icon is possible with any image editing program, this guide will use [Kleki](https://kleki.com) to demonstrate the process. The screenshot should have a transparent background as that makes our job easier.

### Resizing the screenshot
Open Kleki and drag the screenshot into the site. Let it drop onto the "import as new image" section. 

On the right side click the "Edit" tab, then select the "Resize" button.
An interface will appear in which you can edit resolution sizes. Look for the higher pixel count and change that value to `16, 32, 64, 128, 256 [...]` or any desired resolution. Before pressing `OK`, change `Smooth` to `Pixelated` in the dropdown menu as to prevent blurriness.
Hit "OK" to confirm.

The image has been resized, but its height and width are still not identical.
Press ctrl+c and press `To Clipboard` in the appearing interface.

After copying the downsized screenshot, look to the top right. Right next to the Kleki logo, there's a button with a blank white square.
Pressing it will result in the "New Image" interface.
In this interface you want to change the resolution to be the same on both width and height. Input your previously chosen resolution into both boxes. Then change the background to be transparent, you do this by pressing the small rounded button with the grey checker marks.

Press ctrl+v to paste your screenshot, import it "As Layer", then hit "OK".
All that's left to do is to download the finished product. You can do that by either pressing ctrl+s OR pressing the blue download button at the top right, also next to the Kleki logo.

### Adding the Icon

Rename your item icon to have the vehicle name, just like you named your new vehicle texture.
If you went with the given example, you'd have to name it `fordmustang69_ugly.png`.
Add it to the other vehicle item icons. 

Save the changes to the jar (Windows) / recompile the assets (Apple), reboot Minecraft and if everything went well, you will now have a proper item icon for your new vehicle texture!

## STEP 5 - how to feel like mincecraft duolingo
