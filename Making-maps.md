### NOTE, the following tutorial is not working in the current version of the game because the only level is hard-coded in the main scene. You can still do all of it, but you won't be able to test the map.

Making maps is pretty strait-forward, if you know how to use Godot. The whole process requires the combination of simple instancing spells and the base scene spell.

## 1. The scene spell
To start creating the map, you should make a new scene. Do this from the "Scene->New scene" menu item.

![](http://snag.gy/3BavL.jpg).

Right after you create it, you should add a "root" Node2D named "Map". (If you can't find the Add button, read the beginning of the next section, we will explain it a bit more there.) 

After you make it, add a couple of Node2D's to it, to help organise everything. Name the "Crates", "Trees" and "Misc" (or however you like, maybe even a some others, if it helps). 
![](http://snag.gy/3LQSA.jpg)

## 2. The instancing spell
While adding the Node2D's, you might have noticed that there are a few buttons on top of the "Scene" view.

![](http://snag.gy/uEQUr.jpg)

1. The first one (the one with the page icon) is used to add nodes.
2. The second one (with the plus icon) is used for instancing, and we will use it right now!
3. The other buttons are also quite useful, be we won't use them.

So, to add an object, click on the Node2D you want to add it to, and hit the plus button. Then navigate to the scenes folder and choose the object you want to instance. E.g, if you want to add a Crate, you select the "Crates" node, then click the plus button, then the "scenes" folder, and, at last, the "tree.xml" scene.

## 3. Writing the newly produced map into the spellbook

To save your new creation, you should press "ctrl" and "S", and save the map in the "levels" folder, with a .xml extension. Then start the game, and it will show up in the Levels menu.

#### TADAM
Now you can make your own levels, and commit them to the main repository (or just submit a pull-request).