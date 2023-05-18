## In this tutorial you will learn:
* How to Create a New Road
* How to Add Intersection to a Road
* How to Add Connected Roads
* How to Place Extra Elements Along a Road
* How to Snap Roads Together
* How to Deform The Landscape

### Performance Tip (for UE v5.1 & v5.2 users)

Due to a bug in Unreal Engine versions 5.1 and 5.2, performance drops significantly: [https://forums.unrealengine.com/t/moving-or-lengthening-the-spline-in-ue5-1-slows-it-down-excessively-ue5-1-spline-bug/725591](https://forums.unrealengine.com/t/moving-or-lengthening-the-spline-in-ue5-1-slows-it-down-excessively-ue5-1-spline-bug/725591).
To fix it, follow these steps for the Static Meshes used for road splines:
1) Open the static mesh editor and go to Collision --> Remove Collision.
2) Set Collision Complexity to “Use Simple Collision As Complex”.
3) Edit the roads.
4) Reimport the mesh to restore the simple collision.

Note that snapping does not work while collision is disabled.

### Create a New Road
Navigate to Content/SnappyRoads/Blueprints folder. Drag and Drop SnappyRoad blueprint from the folder to your scene.

![pic 1](https://github.com/manekinekodesu/SnappyRoadsBlueprintTool/blob/master/images/st_01.jpg)

Adjust spline as desired.

![pic 2](https://github.com/manekinekodesu/SnappyRoadsBlueprintTool/blob/master/images/st_02.jpg)

You can change the mesh of the road section in DetailsPanel->Spline->SplineMeshes. If you are adding more than one mesh, you can select one of the distribution methods from the Spline->DistibutionMethod dropdown. See the Showcase map on how they can be used.

You can also override materials by adding them to the Spline->MaterialOverrides array. For example, to get a clean looking road, try adding 2 array elements and setting them to MI_Asphalt_Dashed_Clean_Simple & MI_Asphalt_Sidewalk_Clean_Simple. TIP: You can find the materials mentioned by entering their name in the search field.

![pic 2b](https://github.com/manekinekodesu/SnappyRoadsBlueprintTool/blob/master/images/MatOverride.png)

### Add an Intersection to a Road
With the road still selected. Go to "End Mesh" section of the "Details" panel. Click on the "Add End Mesh?"checkbox. Here, you can also change intersection mesh to a different one.

![pic 4](https://github.com/manekinekodesu/SnappyRoadsBlueprintTool/blob/master/images/SpawnLinkedRoads.png)
![pic 3](https://github.com/manekinekodesu/SnappyRoadsBlueprintTool/blob/master/images/st_03.jpg)

### Add  Connected Roads
To add new roads to the intersection, click the SpawnLinkedRoads button. You can also do the same by clicking the Default->AddLinkedRoadsAtEnd button.

Update viewport, if the change is not visible. Now we have two new road segments, attached to the firs one.

![pic 4a](https://github.com/manekinekodesu/SnappyRoadsBlueprintTool/blob/master/images/st_04a.jpg)

### Add Extra Elements
Lets add street lights to our road. Navigate to the "MeshExtra" category and add an array item. 

Set mesh and all the properties and tick "MeshExtraEnabled" checkbox.

![pic 5b](https://github.com/manekinekodesu/SnappyRoadsBlueprintTool/blob/master/images/st_05b.jpg)

### Duplication
To duplicate road segment hit Ctrl+w
Press "Detach" button to free new road from any attached spline points.

![pic 4c](https://github.com/manekinekodesu/SnappyRoadsBlueprintTool/blob/master/images/st_04c.jpg)

Move duplicated road to new position.
Press "Snap" to reattach small road segments, if needed.

![pic 6a](https://github.com/manekinekodesu/SnappyRoadsBlueprintTool/blob/master/images/st_06a.jpg)
![pic 6](https://github.com/manekinekodesu/SnappyRoadsBlueprintTool/blob/master/images/st_06.jpg)

### Snapping
Roughly adjust spline points, so the they appear to be near desired intersection sockets:

![pic 11](https://github.com/manekinekodesu/SnappyRoadsBlueprintTool/blob/master/images/st_11.jpg)

Click on the "Snap" checkbox. The road now snaps into place:

![pic 12](https://github.com/manekinekodesu/SnappyRoadsBlueprintTool/blob/master/images/st_12.jpg)

### Project to Surface
This function adjusts height of spline points above landscape so that the road mesh appears to be lying on top.
Select any road spline and hit Ctrl+shift+a to select all the instances in your scene.
For the pavements to be flush with landscape we need do set ProjectOffset to -23 units and click "ProjectSpline" button.

![pic 10](https://github.com/manekinekodesu/SnappyRoadsBlueprintTool/blob/master/images/ProjectSpline.png)
![pic 7](https://github.com/manekinekodesu/SnappyRoadsBlueprintTool/blob/master/images/st_07.jpg)

### Deforming The Landscape
Now we need to modify the Landscape so the road is visible again.
With all road actors still selected, take the following steps:
1. Pick your landscape
2. Type the name of the landscape layer you want to modify(Make sure it's the topmost layer and it's reserved for splines)(TIP: To reserve a layer for splines right click on it's name and choose 'Reserve for Splines' option)
3. Select layerinfo to paint with
4. Adjust other settings as needed (TIP: To get initial values you can check and then uncheck EffectiveWidth:Auto)
5. Press DeformLandscape button:

![pic 8](https://github.com/manekinekodesu/SnappyRoadsBlueprintTool/blob/master/images/DeformLandscape.png)
![pic 8a](https://github.com/manekinekodesu/SnappyRoadsBlueprintTool/blob/master/images/st_08.jpg)

### Final Tweaks
A few more clicks and that's what we have here:

![pic 10b](https://github.com/manekinekodesu/SnappyRoadsBlueprintTool/blob/master/images/st_10b.jpg)

#### [Deprecated] Note On How to Set Landscape Paint Layers (Once Per level)
To assign landscape paint layers, select road actor and hit Ctrl+e
Navigate to macros section open "SetLandscapeLayerInfo" macro and fill array with your layer info objects, recompile blueprint.

![pic 13](https://github.com/manekinekodesu/SnappyRoadsBlueprintTool/blob/master/images/st_13.jpg)

After that, to paint landscape with spline, you only need to set "Paint Layer ID" in the Landscape group.

![pic 10a](https://github.com/manekinekodesu/SnappyRoadsBlueprintTool/blob/master/images/st_10a.jpg)

## Tips:
* After spline editing, if you wish to align actor origin to the start of the spline, push "Reset origin" button & click "Update Needed!" checkbox (you might need to deselect and then select object again to see changes):

![pic 4d](https://github.com/manekinekodesu/SnappyRoadsBlueprintTool/blob/master/images/st_04d.jpg)

* After intersection has been moved, to update connected roads, hit Ctrl+shift+a and select update checkbox.

![pic 4f](https://github.com/manekinekodesu/SnappyRoadsBlueprintTool/blob/master/images/st_04f.jpg)

* You can access the spline inside road from other actors, cars for example, to make them follow it. Example blueprint is included in demo level.

* You can snap two road endpoints together directly without enabling intersection meshes