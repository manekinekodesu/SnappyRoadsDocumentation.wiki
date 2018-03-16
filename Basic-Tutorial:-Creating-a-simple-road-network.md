### In this tutorial you will learn:
1. How to ...
1. How to ...

1.
2.
3.

Navigate to the Content/SnappyRoad/Blueprints folder.
Drag and Drop SnappyRoad blueprint from the folder to your scene.

![pic 1](https://github.com/manekinekodesu/SnappyRoadsBlueprintTool/blob/master/images/st_01.jpg)

Adjust spline as desired.

![pic 2](https://github.com/manekinekodesu/SnappyRoadsBlueprintTool/blob/master/images/st_02.jpg)

Add intersection at the end:
 With the road still selected. Go to "End Mesh" section of the "Details" panel.
 Click on the "Add End Mesh?"checkbox. Here, you can also change intersection mesh to a different one.

![pic 2a](https://github.com/manekinekodesu/SnappyRoadsBlueprintTool/blob/master/images/st_02a.jpg)
![pic 3](https://github.com/manekinekodesu/SnappyRoadsBlueprintTool/blob/master/images/st_03.jpg)

Add  connected roads to the intersection
 Navigate to the "Default" section and click once on the "Add Children at End Mesh" button.

![pic 4](https://github.com/manekinekodesu/SnappyRoadsBlueprintTool/blob/master/images/st_04.jpg)

 Update viewport if the change is not visible. Now we have two new road segments attached to the firs one.

![pic 4a](https://github.com/manekinekodesu/SnappyRoadsBlueprintTool/blob/master/images/st_04a.jpg)

Repeat as necessary
 You can adjust them now as  needed.

Lets add street lights to our road. Navigate to the "Optional" section and add array item. 

![pic 5a](https://github.com/manekinekodesu/SnappyRoadsBlueprintTool/blob/master/images/st_05a.jpg)

Set mesh and all the properties and tick "Opt Enabled" checkbox

![pic 5](https://github.com/manekinekodesu/SnappyRoadsBlueprintTool/blob/master/images/st_05.jpg)
![pic 5b](https://github.com/manekinekodesu/SnappyRoadsBlueprintTool/blob/master/images/st_05b.jpg)

To duplicate road segment hit Ctrl+w
Press "Detach" button to free any attached spline points

![pic 4c](https://github.com/manekinekodesu/SnappyRoadsBlueprintTool/blob/master/images/st_04c.jpg)

Move duplicated road to new position
Press "Snap" to reattach small road segments if needed

![pic 6a](https://github.com/manekinekodesu/SnappyRoadsBlueprintTool/blob/master/images/st_06a.jpg)
![pic 6](https://github.com/manekinekodesu/SnappyRoadsBlueprintTool/blob/master/images/st_06.jpg)


Select road spline hit Ctrl+shift+a
Select align to surface
It will adjust height of spline points above landscape so that the road mesh appears to be lying on top.
For the pavements to be flush with landscape we need do set offset to -23 units and click "Align to Surface" checkbox

To paint landscape layer select road actor and hit Ctrl+e
Navigate to macros section open macro fill array with your layer info objects
compile blueprint

Select landscape object
Select layer id and press "Apply landscape"


To attach road to intersection align them roughly and select "snap" checkbox

Tips:
After spline editing, if you wish to align actor origin to the start of the spline, push "Reset origin" button
After intersection has been moved, to update connected roads, hit Ctrl+shift+a and select update checkbox.
You can access the spline inside road from other actors, for path following. Example blueprint is included in demo level.