
# Implementation
1. Files imglib.c and imagelib.h are copied from a [ppm IO toolkit](https://rosettacode.org/wiki/Category:Raster_graphics_operations) provided by Rosettacode. (It's recommended to use the codes here instead of the original version because that one have several typos and bugs)

2. Files seam_carving.c and seam_carving.h contain the main functions.

3. main.c is the interface.

# Different Kernels for edge detection

* Central difference: We used 

[](https://wikimedia.org/api/rest_v1/media/math/render/svg/6005db585533cb3c450a113ae7302c49fa247f6a)

* Sobel Operatior:

![](https://wikimedia.org/api/rest_v1/media/math/render/svg/848abd56e0e33cf402f01183bfe1f68a93fb34a9)

# more ideas

## interface for picture formats through a pipe & API implementation
With the popular [ImageMagick](http://imagemagick.org/script/index.php), one can easily implement 

## size expansions

## interactive foreground area editing