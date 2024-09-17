# AnchorRotationFrom3D

Like [[AnchorPositionFrom3D]] this Component tracks a 3D object on a canvas, but rather than moving the canvas object to the projected position, the canvas object is rotated towards the projection. This can be used as a HUD arrow to indicate the direction relative to the camera.

The parent RectTransform will enclose the canvas object, so that eg the HUD arrow will remain on the border of the screen.