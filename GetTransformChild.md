# GetTransformChild

Can be used to eg randomly or sequentially select between a number of waypoints, or to randomly activate children.

`OnSelect` event is invoked when a new child is selected. `OnDeselect` event is invoked with the child that was previously selected. This makes it possible to eg activate a child and then deactivate it when the next child is selected.

Mode can be one of four:
* Sequential - the next child is selected
* Random - a random child is selected (the same can be chosen many times)
* (From `v1.7`) BackSequential - the previous child is selected
* (From `v1.7`) RandomSequential - all children are selected but in random order
