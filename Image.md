## About

A collection of helpers for Texture2D 

## Reference the library

``` C#
using CI.WSANative.Image;
```

## Create a Texture2D from raw image data

``` C#
WSANativeImage.LoadImage(aByteArray);
```

## Crop a Texture2D

``` C#
WSANativeImage.Crop(texture2D, 0, 0, 128, 128);
```