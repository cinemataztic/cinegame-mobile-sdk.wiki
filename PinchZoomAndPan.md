# PinchZoomAndPan

Pinch zoom and pan a child UI element inside a parent rect (crop area). On non-multitouch platforms the mouse wheel is used for zooming.

Can be used to create a scrollable and zoomable map, or a profile image cropping tool.

When Crop method is invoked, it will invoke the OnCropUV event with the UV Rect of the crop area. This can be used for setting the uvRect on a RawImage. 

If the OnCropTexture event has any listeners, and the content is a UI Image or RawImage, a Texture2D cropped to the same area will be created and sent to these listeners