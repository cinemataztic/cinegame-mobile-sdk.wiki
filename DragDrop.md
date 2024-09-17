# DragDrop

The user can drag a canvas object within a parent RectTransform. The relative coordinates ([0..1],[0..1]) can be replicated to a game host.

You can optionally limit the movement to an internal ellipse (creating eg a circular joystick movement).

You can optionally interpolate smoothly the dragged object to its original location when the user stops dragging (like a joystick)