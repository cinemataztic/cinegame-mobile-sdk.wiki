Compare a dynamic value, distance, dot product, line-of-sight or angle against specific thresholds, and invoke events based on these.

You can invoke simple arithmetic operations such as `Add`, `Subtract`, `Multiply` and `Divide`, boolean operations (`And`, `Or`, `Xor`), specify whether the threshold events should fire continuously each `Interval` or only when `Value` passes one of the thresholds, and you can also source the value from a field, a property or a method return value on an arbitrary component.  
If you're sourcing a boolean value or using a boolean operation, _false_ is represented as 0 and _true_ is represented as 1.

Example uses: 
* You can use it as a counter so that when a set amount of events have occurred (eg hits or deaths), you can invoke a method or set a property
* You can change color or enable GameObjects based on which side of a wall an object is located
* You can enable a button or action based on the angle between two objects
* You can set a NavMeshAgent destination based on line-of-sight between NPC and the player
* You can monitor a property of a specific Component and invoke events when it changes

### Spatial logic
You cannot directly compare complex types such as `Vector3` or `Quaternion`, but you can compare the dot product or angles between objects. So instead of eg comparing the Y position of an object with a specific value, you can set a dummy object at the Y position you want as a threshold and then compare the dot product with it. The same with rotation angles.

### Functions
* **Value** - this can be a simple counter of events (kills, items, lives etc), it can be a boolean operation or some more advanced arithmetic logic (through invoking the Multiply or Divide methods). It can also be a readout of a property of the SourceObject-- for instance, the Transform.childCount property, or Transform.GetSiblingIndex, which can then invoke events based on the value of those.
* **Distance** - the distance between the SourceObject and Other's `Transform.position`.
* **Angle** - the angle between the SourceObject and Other's `Transform.rotation`.
* **UpDown** - the dot product between SourceObject's `Transform.up` and the vector between SourceObject and Other's `Transform.position`.
* **LeftRight** - same as UpDown but using SourceObject's `Transform.right`.
* **ForwardBack** - same as UpDown but using SourceObject's `Transform.forward`.
* **LineOfSight** - casts a ray from SourceObject to Other's `Transform.position` and sets `Value` to 0 if blocked or 1 if nothing was blocking
 
_Pro tip: Since v1.3.0, You can set the `Tolerance` property to a small amount to prevent "flickering" around a threshold-- for instance, if the distance between two objects is hovering around a threshold, you may get a lot of events below/above. If you set a small tolerance, you can dampen this behaviour._

_Pro tip #2: If you're using this component as a counter, you can modulate (or "loop") the value eg between 0 and 100 by setting a threshold event at 100 which invokes the Subtract() function with a parameter of 100_

_Pro tip #3: A simple timer can be implemented by checking the Continuous property and setting an interval of eg 1 second and invoking the Add method from the OnBelow event with a parameter of 1. Then you can set a threshold of eg 10 to invoke some property or method after 10 seconds._

_Pro tip #4: You can use the Logic component to format values to a string, eg for output in a Text component. Just invoke the SetValue () method and the OnUpdateString event will be invoked with the formatted string.