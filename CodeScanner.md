This is for generating and scanning QR-codes or Barcodes.

For scanning, attach it to a GameObject with a RawImage Component. When activated, it will request access to the primary camera on the device. The camera feed texture will be shown in the RawImage. When a code is detected, it will invoke the OnRead event with the translated content, eg a URL or a product ID.

For generating, simply invoke the method called Generate with the desired string content as parameter.