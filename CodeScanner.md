This is for generating QR-codes or Barcodes. Starting from mobile SDK v1.4.0, we can also scan codes.

For scanning, attach it to a GameObject with a `RawImage` component. When activated, it will request access to the primary camera on the device. If the user denies access to the camera, the `OnDenied` event will be invoked and no scanning will occur. 
The camera feed texture will be shown in the RawImage. When a code is detected, it will invoke the `OnRead` event with the translated content, eg a URL or a product ID.

You can pre-validate the code using a Regex. If the code fails to validate (eg if it's not a valid URL or a specific product code format) the `OnInvalidCode` event will be fired instead of the `OnRead` event.

For generating, simply invoke the method called Generate with the desired string content as parameter. The OnWrite event will be invoked with the generated `Texture2D`. Optionally, the component can request full brightness on the screen to ease scanning.
