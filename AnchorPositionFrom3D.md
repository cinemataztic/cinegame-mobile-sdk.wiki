Projects a GameObject’s world position onto a canvas. This can be used to create speech bubbles, Heads-Up Display, hints, radars etc, or you can overlay a 2D effect on a 3D object.

If the source GameObject moves behind the camera and has a CanvasGroup Component attached to it, the alpha will be smoothly interpolated to 0 as the GameObject moves through the frustrum and vice versa.

![Example of a speech bubble using AnchorPositionFrom3D to project the position of the barrel onto a canvas](https://github.com/user-attachments/assets/501edd5c-162f-4d77-b9c5-630369143993)
