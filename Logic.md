# Logic

Compare a dynamic value, distance, dot products, line-of-sight or angles against specific thresholds, and invoke events based on these.

You can invoke simple arithmetic operations such as add, subtract, multiply and divide, boolean operations (and, or, xor), specify whether the threshold events should fire continuously each frame or only when passing one of the thresholds, and you can source the value from a field, a property or a method return value on an arbitrary component.  Example uses: 
* You can use it as a counter so that when a set amount of events have occurred (eg hits or deaths), you can invoke a method or set a property
* You can change color or enable GameObjects based on which side of a wall an object is located
* You can enable a button or action based on the angle between two objects
* You can set a NavMeshAgent destination based on line-of-sight between NPC and the player
* You can monitor a property of a specific Component and invoke events when it changes

You cannot directly compare complex types such as Vector3 or Quaternion, but you can compare the dot product or angles between objects. So instead of eg comparing the Y position of an object with a specific value, you can set a dummy object at the Y position you want as a threshold and then compare the dot product with it. The same with rotation angles.