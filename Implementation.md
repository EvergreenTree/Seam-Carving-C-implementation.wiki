
# Implementation
1. Files imglib.c and imagelib.h are copied from a [ppm IO toolkit](https://rosettacode.org/wiki/Category:Raster_graphics_operations) provided by Rosettacode. (It's recommended to use the codes here instead of the original version because that one have several typos and bugs)

2. Files seam_carving.c and seam_carving.h contain the functions.

3. main.c is the interface.

# Different Kernels for edge detection

* Central difference: Note -- after filtering with a 3*3 window, the picture size will shrink for each direction. So for margin values, enlarging the margin by 1 is used here, in order to get outcome with the same size of the original picture.

* Sobel Operatior: The 3*3 filter is given by:

![](https://wikimedia.org/api/rest_v1/media/math/render/svg/848abd56e0e33cf402f01183bfe1f68a93fb34a9)

![](http://chart.apis.google.com/chart?cht=tx&chl=E=|L_x|%2B|L_y|)

## Comparison:
Original:

![](https://raw.githubusercontent.com/EvergreenTree/Seam-Carving-C-implementation/master/pic/eiffel/eiffel.jpg)

Seam-carve by half:

![](https://raw.githubusercontent.com/EvergreenTree/Seam-Carving-C-implementation/master/pic/eiffel/eiffel_seam.jpg)

Outcome:

![](https://raw.githubusercontent.com/EvergreenTree/Seam-Carving-C-implementation/master/pic/eiffel/eiffel_half.jpg)

Comparison by scaling:

![](https://raw.githubusercontent.com/EvergreenTree/Seam-Carving-C-implementation/master/pic/eiffel/eiffel_scale.jpg)


# More ideas:
## interface for picture formats through a pipe & API implementation
With [ImageMagick](http://imagemagick.org/script/index.php), one can easily implement a pipe of the function which allows arbitrary picture formats that ImageMagick can handle (commented in the code).

## Horizontal shrinkage
It's exactly the same to delete seams that are horizontal (left-to-right), provided in the code.

## Size Expansions (Enlarging)
Insert seams with averaging its two neighbors who have the least energy. Furthermore, Content Amplification is mentioned in the reference.

## interactive foreground/background area editing
The automatic-computed energy is usually not perfect, so it's helpful to adjust it manually, or with further modification, for example:
1. Face recognition (e.g. built-in in ImageMagick)
2. Mark manually with mouse (e.g. python-opencv, used in [Implementation of GrabCut](https://github.com/Orcuslc/GrabCut/blob/master/grabcut.py), co-authored with Orcuslc during undergrad)
3. Other energy functions, other than edge detection which is used here. e.g. Grabcut above (set foreground as 5 Gaussian clusters with EM), or as simple as Scaling energy as larger for pixels near the center, etc.