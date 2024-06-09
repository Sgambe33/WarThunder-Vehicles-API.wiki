The API allows access to the images used by the game. Since there are over 4000 images I suggest to cache them if you need them a lot to reduce bandwidth usage. The following are the supported types of image. Full coverage is not guaranteed.


# Statcard images

Statcard images can be found at the following URL: `https://www.wtvehiclesapi.sgambe.serv00.net/assets/images`. Just append the vehicle identifier and the `.png` file extension to it and an image will be returned if present.

*Example*:

The URL `https://www.wtvehiclesapi.sgambe.serv00.net/assets/images/yak-7b.png` returns:

![yak-7bimage](https://www.wtvehiclesapi.sgambe.serv00.net/assets/images/yak-7b.png)

# Techtree images

Techtree images can be found at the following URL: `https://www.wtvehiclesapi.sgambe.serv00.net/assets/techtrees`. Just append the vehicle identifier and the `.png` file extension to it and an image will be returned if present.

*Example*:

The URL `https://www.wtvehiclesapi.sgambe.serv00.net/assets/techtrees/yak-7b.png` returns:

![yak-7btechtree](https://www.wtvehiclesapi.sgambe.serv00.net/assets/techtrees/yak-7b.png)

# Modification icons

Modification icons path is returned when fetching a specific vehicle and specified for each modification in the `modifications` field. Just append that path to this URL: `https://www.wtvehiclesapi.sgambe.serv00.net/assets/` and an image will be returned if present. Note: not all modifications have an icon unfortunately.

*Example*:

The modification `heli_night_vision_system` has this icon `modifications/night_vision_device.png`, so by just appending this path you will receive this:

![nightvisionicon](https://www.wtvehiclesapi.sgambe.serv00.net/assets/modifications/night_vision_device.png)


 