## In this tutorial you will learn:
* How to Create a New Road
* How to Add Intersection to a Road
* How to Add Connected Roads
* How to Place Extra Elements Along a Road
* How to Snap Roads Together
* How to Deform The Landscape

### Performance Tip (UE5.1+):
To improve performance, follow these steps for the Static Meshes used for road splines:
1) Open the static mesh editor and go to Collision --> Remove Collision.
2) Set Collision Complexity to “Use Simple Collision As Complex”.
3) Edit the roads.
4) Reimport the mesh to restore the simple collision.

### Create a New Road
Navigate to Content/SnappyRoads/Blueprints folder. Drag and Drop BP_SnappyRoad blueprint from the folder to your scene.

![pic 1](https://github.com/manekinekodesu/SnappyRoadsBlueprintTool/blob/master/images/st_01.jpg)

Adjust spline as desired.

![pic 2](https://github.com/manekinekodesu/SnappyRoadsBlueprintTool/blob/master/images/st_02.jpg)

You can change the mesh of the road section in DetailsPanel->Spline->SplineMeshes. If you are adding more than one mesh, you can select one of the distribution methods from the Spline->DistibutionMethod dropdown. See the Showcase map on how they can be used.

You can also override materials by adding them to the Spline->MaterialOverrides array. For example, to get a clean looking road, try adding 2 array elements and setting them to MI_Asphalt_Dashed_Clean_Simple & MI_Asphalt_Sidewalk_Clean_Simple. TIP: You can find the materials mentioned by entering their name in the search field.

![pic 2b](https://github.com/manekinekodesu/SnappyRoadsBlueprintTool/blob/master/images/MatOverride.png)

### Add Intersections to The Road
With the road still selected, click on the Snapping->SpawnConnectedIntersections button.
<!--
![pic 4](https://github.com/manekinekodesu/SnappyRoadsBlueprintTool/blob/master/images/SpawnLinkedRoads.png)
-->
![pic 3](https://github.com/manekinekodesu/SnappyRoadsBlueprintTool/blob/master/images/st_03.jpg)

### Add  Connected Roads
To add new roads to the selected intersection, click on the Connect->SpawnConnectedRoads button.

Update viewport, if the change is not visible. Now we have two new road segments, attached to the firs one.

![pic 4a](https://github.com/manekinekodesu/SnappyRoadsBlueprintTool/blob/master/images/st_04a.jpg)

You can also connect 2 intersections with a new road by clicking on the "Pick Actor from scene" button to the left of "Connect To" property and picking another intersection. After, just click on the "Connect" button and a new Road will be created. 

### Add Extra Elements
Lets add street lights to our road. Navigate to the "MeshExtra" category and add an array item. 

Set mesh and all the properties and tick "MeshExtraEnabled" checkbox.

![pic 5b](https://github.com/manekinekodesu/SnappyRoadsBlueprintTool/blob/master/images/st_05b.jpg)

### Duplication
To duplicate road segment hit Ctrl + D or Alt drag the Road Actor and
click on the Snapping->Detach button to free the new road from any connected intersections.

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
This function adjusts height of the spline points above the landscape so that the road mesh appears to be lying on top.
Select any road spline and hit Ctrl+Shift+A to select all the Road Actors in your scene if you want to modify all roads at once.
For the pavements to be flush with the landscape we need do set LandscapeDeforation->ProjectOffset property to -23 units and click on the "ProjectSpline" button.

![pic 10](https://github.com/manekinekodesu/SnappyRoadsBlueprintTool/blob/master/images/ProjectSpline.png)
![pic 7](https://github.com/manekinekodesu/SnappyRoadsBlueprintTool/blob/master/images/st_07.jpg)

### Deforming The Landscape
Now we need to modify the Landscape so the road is visible again.
With all Road Actors still selected, take the following steps:
1. Pick your Landscape
2. Type the name of the Landscape layer you want to modify(Make sure it's the topmost Layer and it's reserved for splines)(TIP: To reserve a layer for splines right click on it's name and choose 'Reserve for Splines' option)
3. Select LayerInfo to paint with
4. Adjust other settings as needed (TIP: To get initial values you can check and then uncheck EffectiveWidth:Auto)
5. Press DeformLandscape button:

![pic 8](https://github.com/manekinekodesu/SnappyRoadsBlueprintTool/blob/master/images/DeformLandscape.png)
![pic 8a](https://github.com/manekinekodesu/SnappyRoadsBlueprintTool/blob/master/images/st_08.jpg)

### Final Tweaks
A few more clicks and that's what we have here:

![pic 10b](https://github.com/manekinekodesu/SnappyRoadsBlueprintTool/blob/master/images/st_10b.jpg)

#### [Deprecated] Note On How to Set Landscape Paint Layers (Once Per level)
To assign landscape paint layers, select road actor and hit Ctrl+E
Navigate to macros section open "SetLandscapeLayerInfo" macro and fill array with your layer info objects, recompile blueprint.

![pic 13](https://github.com/manekinekodesu/SnappyRoadsBlueprintTool/blob/master/images/st_13.jpg)

After that, to paint landscape with spline, you only need to set "Paint Layer ID" in the Landscape group.

![pic 10a](https://github.com/manekinekodesu/SnappyRoadsBlueprintTool/blob/master/images/st_10a.jpg)

## Tips:
* After spline editing, if you wish to align actor origin to the start of the spline, push "Reset origin" button & click "Update Needed!" checkbox (you might need to deselect and then select object again to see changes):

![pic 4d](https://github.com/manekinekodesu/SnappyRoadsBlueprintTool/blob/master/images/st_04d.jpg)

* To flip direction of the road spline, click on the Utilities->ReverseSpline button

* After intersection has been moved, to update connected roads, hit Ctrl+shift+a and select update checkbox.

![pic 4f](https://github.com/manekinekodesu/SnappyRoadsBlueprintTool/blob/master/images/st_04f.jpg)

* You can access the spline inside road from other actors, cars for example, to make them follow it. Example blueprint is included in demo level.

* You can snap two road endpoints together directly without enabling intersection meshes