# AngularPointer

Translates a screen point to a rotational angle relative to a pivot point. Eg for controlling the direction of a turret gun, a steering wheel etc.
The component is fed with PointerEventData from an [EventTrigger](https://docs.unity3d.com/2021.3/Documentation/Manual/script-EventTrigger.html) Component and the Pointer property is then rotated to point it's forward vector towards the pointer event position. Optionally the rotation angle is replicated to a game host.