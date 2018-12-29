## About

Add and remove secondary tiles from the home screen

## Reference the library

``` C#
using CI.WSANative.Tile;
```

## Create a secondary tile

``` C#
WSANativeTile.CreateSecondaryTile("TileId", "Tile Name", new Uri("ms-appx:///Assets/MyTile.png"), true, null);
```

## Remove a secondary tile

``` C#
WSANativeTile.RemoveSecondaryTile("TileId");
```

## Find all secondary tiles belonging to your app

``` C#
WSANativeTile.FindAllSecondaryTiles();
```