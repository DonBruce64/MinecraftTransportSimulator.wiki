~_"I want to make a Pack for MTS!"_, 

said the unsuspecting user, full of glee and optimism, not yet aware of the horrors that lie ahead...

## BASICS

You do **NOT** need to know Java in order to make a Pack for MTS!
What do DO need is the following:
- any **text editing program**, recommended are `Notepad++` for Windows & `BBedit` for Apple devices
- a **3D modelling program** such as [Blender](https://www.blender.org/download/) or [Blockbench](https://www.blockbench.net)
- an **Image editor** such as [Kleki](https://kleki.com), `Paint.net`, `Photoshop`, `Gimp`, or directly in the modelling program, if supported
- a sound editing program such as [Audacity](https://www.audacityteam.org/)
- a sound recording program like `fesfsf` for windows or [Audio Hijack](svsrvs) for Apple devices.

## STEP 1 - Understanding File Structure
Great, you have all your tools ready? Let's dive in!

What is important is that you do not start from scratch! Thats called Masochism and we don't want even more masochists among us.

You are going to download the [Official Content Pack](https://www.curseforge.com/minecraft/mc-mods/transport-simulator-official-vehicle-set) first. The file comes in a .jar format, all the interesting stuff is inside! If you're on Windows, use `WinRar` to extract its contents, if you're on Apple, you need to use [The Unarchiver](https://theunarchiver.com).

After extracting, you're gonna see a lot of files filed away in even more files. Don't worry if it feels overwhelming at first, that's normal for weak individuals like you ;)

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
