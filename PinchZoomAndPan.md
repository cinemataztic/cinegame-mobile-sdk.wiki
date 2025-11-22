# PinchZoomAndPan

Pinch zoom and pan a child UI element inside a parent rect (crop area). On non-multitouch platforms the mouse wheel is used for zooming.

Can be used to create a scrollable and zoomable map, or a profile image cropping tool.

When Crop method is invoked, it will invoke the OnCropUV event with the UV Rect of the crop area. This can be used for setting the uvRect on a RawImage. 

If the OnCropTexture event has any listeners, and the content is a UI Image or RawImage, a Texture2D cropped to the same area will be created and sent to these listeners.

**UPDATE v2.2.0**: You can now rotate the child UI element as well, using multitouch-screen or -pad. The OnCropUV event will only trigger if the rotate feature is not enabled. The OnCropTexture will generate a correctly rotated, zoomed and panned, readable texture.
When the rotate feature is enabled, you can choose to use a circular boundary (eg for avatars). This will let the user go close to the borders of the child UI element while rotated.