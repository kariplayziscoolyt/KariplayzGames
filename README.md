# Geometry Challenge – Level Editor Guide

Welcome to the official **Geometry Challenge Level Editor**!  
This editor gives you **full control** over creating levels – and even entire games if you want – using GDevelop.

## What Is This Editor?

This is the **official Geometry Challenge Level Editor**, provided as a full GDevelop project file.  
You have complete control: place objects, build mechanics, create effects, or even make entire games.

## What You Can Create

With this editor, you can build:
- Custom Geometry Challenge levels
- Full platforming stages
- Challenge maps
- Mini-games
- Experimental mechanics
- Entire standalone games if you want

Anything you can build in GDevelop, you can submit as a Geometry Challenge level.

## How to Open the Editor in GDevelop

I recommend getting the GDevelop app (for Desktop, iOS, and Android), but you can use GDevelop in your browser too.  
Download the project folder, then open the **game.json** file in GDevelop.

(If you don’t know how to open a .json file in GDevelop… that’s on you LOL.  
I recommend searching “How to open a JSON file in GDevelop” on YouTube.)

## Setting up your level

In the objects panel you will see **LevelName**. Double-click it and you should see a box that says “Level Name.” Delete it and type your level name. You can also click **font**, then choose **Asset Store** for fonts.

In the objects panel you will see **LevelCreator**. Double-click it and you should see a box that says “By -”. Delete the “-” and type the name you would like to be called.

Pick a song for the level, then go to the objects panel and double-click **SongName**. Remove “Double Ace” and add your song title. Then double-click **SongCreator**, delete “Gearify-ONE1,” and add the person who made your song. (Later I will explain how to put the song in the level.)

Good songs to use:  
Shiawase by Dion Timmer,  
Shiawase VIP by Dion Timmer,  
Glorious Morning by Waterflame,  
Sphere by CreoMusic,  
Dimension by CreoMusic,  
Sonic Blaster by F-777,  
Lightmare by CreoMusic,  
Memory by CreoMusic

## How to open level scene

At the top you should see:
- LevelMenu  
- Level  

Click **Level**.

## Placing Objects

On the right side of GDevelop, you should see the **Objects Panel**. This is where all the objects for the level are stored.

To place an object:

1. Click on the object you want to place.
2. Drag it into the scene (the big area in the middle).
3. Move it around with your mouse until it's where you want it.
4. You can resize some objects by clicking and dragging the corners.
5. To rotate an object, click it and use the rotation handle (the little circle).

If you want to duplicate an object, right-click it and press **Duplicate**, or hold **Ctrl** (or **Cmd** on Mac) and press **D**.  
If you want to delete an object, select it and press **Delete** or **Backspace** on your keyboard.

## How to add your song to the level

To add your song to the level, follow these steps:

1. Go to the **Level** scene.
2. At the top of GDevelop, click on the **Events** tab.
3. You should see an action that says **Play audio file** with the Double Ace song.
4. Click the action, then click **Replace**.
5. Import your song file.

## How to export your level to gd.games

When your level is ready to publish, follow these steps:

1. At the top left you should see three lines (a hamburger menu). Click it, then click **Properties and Icons**.
   - For Game Name, put: `[yourlevelname] - geometry challenge`
   - For Authors, put everyone who worked on the level (they all need a gd.games/GDevelop account)
   - Device orientation: **Landscape**
   - Version number: the version of your level
   - Publisher name: the name you want to be called
   - Minimum FPS: **0**
   - Maximum FPS: **240**
   - (Optional) Click the Icons tab and give your level an icon.
2. At the top of GDevelop, click **Share**.
3. Choose **gd.games**.
4. Wait for the build to finish (this might take a few minutes).
5. When it’s done, **DO NOT** click **Publish to gd.games**.  
   This will ruin the process, and if people click it, gd.games might get flooded with Geometry Challenge levels.

If your game is hidden:
- You probably didn’t set visibility to Public.
- Or you didn’t finish filling out the required fields.
- Or you exported but didn’t actually click Publish.

Once published, your level will have a gd.games link you can share anywhere.

## How to submit your level on YouTube

To submit your level to the Geometry Challenge community, follow these steps:

1. Record your gameplay of the level (use OBS, Medal, Xbox Game Bar, iOS official recorder, or anything you like).
2. Upload the video to YouTube.
3. In the title, put your level name followed by **- #geometrychallangelevel** (the typo is on purpose).  
   Example: `Shiawase Rush - #geometrychallangelevel`
4. In the description, include your gd.games link so people can play your level.  
   When you export it, it should give you a link — the game is only playable from that link, that’s how Geometry Challenge opens it.
5. Add the hashtag **#geometrychallangelevel** so the game can find your level.

Once uploaded, your level is officially part of the Geometry Challenge community!

## How do I end my level

If you are making a regular Geometry Challenge level, you should have a **down_arrow** object.  
Wherever you place this is where your level ends.

The level ends when the player’s **X position** reaches the **down_arrow**’s X position  
(so you usually put it at the far right of your level).

If you’re going all‑out and making an entire game… that’s on you LOL.  

For a normal Geometry Challenge level, it’s based on **X position**.  
But if you’re making a platformer‑style game, it usually makes more sense to end the level when the player actually **touches** the arrow (matching X and Y — and Z too if it’s 3D), and then make it open this link:

https://gd.games/kariplayziscool_yt/geomotry-challange

## What if I want to make a full game?

Don’t worry, I got you. Here are links to the **official GDevelop tutorials** if you want to go beyond levels and make full games:

- Beginner tutorials: https://www.youtube.com/watch?v=OsPTdjhqur8&list=PL3YlZTdKiS8-wDBb_40p7symnBvIub90S
- Intermediate tutorials (partially outdated): https://www.youtube.com/watch?v=5NzMs1JRuXA&list=PL3YlZTdKiS89LrdlHcHo5vePN3O3UhGwm
- Game Mechanics tutorials: https://www.youtube.com/watch?v=0aGBYsrGwm0&list=PL3YlZTdKiS8-7YsDWcVItW2KKrvB79moJ
- Examples tutorials: https://www.youtube.com/watch?v=mckuSpr8vio&list=PL3YlZTdKiS88iYgcne_mR-Gyhp288zeir
- GDevelop Tips: https://www.youtube.com/watch?v=v_J5cme-dfo&list=PL3YlZTdKiS8_7buKCb624RffbyTGNGoDL
- Advanced tutorials: https://www.youtube.com/watch?v=Fm-BJDTaBCg&list=PL3YlZTdKiS8-W9nD6JYX1P1Sghj0VwnfWOa
- In‑depth tutorials: https://www.youtube.com/watch?v=2eOhvUIL4vg&list=PL3YlZTdKiS886KwTTyWJ3Zg1CjZq9jxvI
- Live Streams (probably tutorial streams but I never watched them, still part of the official tutorials category):  
  https://www.youtube.com/watch?v=qBRpuM5m1NA&list=PL3YlZTdKiS8_i4PuN6sDaG3N-R63WLf8D

## Feedback

If you have ideas, bugs, suggestions, or things you want added to the editor, you can leave feedback here:

- Open the **Issues** tab on this GitHub page.
- Click **New Issue**.
- Tell me what’s wrong, what’s confusing, or what you want added.

Later on, I’ll turn the most common questions into a full **FAQ** section so new creators don’t have to ask the same things over and over.
