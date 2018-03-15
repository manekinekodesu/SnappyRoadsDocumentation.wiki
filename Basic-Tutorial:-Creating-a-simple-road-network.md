In this tutorial you will learn:
1. How to ...
1. How to ...

1.
2.
3.

Drag SnappyRoad blueprint from Content/SnappyRoad/Blueprints to scene.
Adjust spline as desired.
Add intersection at the end
Add  connected roads to the intersection
Repeat as necessary

Select road spline hit Ctrl+shift+a
Select align to surface

To duplicate road segment hit Ctrl+w
Press "Detach" button to free any attached spline points
Move duplicated road to new position
Press "Snap" to reattach roads

To paint landscape layer select road actor and hit Ctrl+e
Navigate to macros section open macro fill array with your layer info objects
compile blueprint

Select landscape object
Select layer id and press "Apply landscape"

To add optional objects, navigate to the optional section and add array item, set mesh and all the properties and select checkbox

To attach road to intersection align them roughly and select "snap" checkbox

Tips:
After spline editing, if you wish to align actor origin to the start of the spline, push "Reset origin" button
After intersection has been moved, to update connected roads, hit Ctrl+shift+a and select update checkbox.