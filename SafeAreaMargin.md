Attaching this to a RectTransform will adjust the AnchorMin and AnchorMax to the Screen.safeArea rect. This is especially useful for devices like the newer iPhone and Android models with notches, as well as the navigation bar on iPhones.
You can optionally define four RectTransform properties (TopLeft, TopRight, BottomLeft, BottomRight) which will be adjusted according to notch sizes.
The OnAdjusted event will invoke if the display has a safeArea smaller than the actual screen size, you can use this to reparent or (de)activate certain elements.

![1*XJro6ujERnKVXIcDVXy6kw](https://github.com/user-attachments/assets/532164ce-3717-4cb9-88d6-e7d1f1173148)
