Welcome to the Seam-Carving-C-implementation wiki!

Seam carving, also known as "Content-Aware Image Resizing" by the original author, is a technique to change the size of an image without hurting its important contents. The idea of the algorithm is to compute the "energy" of each pixel to represent its importance, and then use Dynamic Programming to compute the vertical or horizontal "seam" with the least energy so as to delete exactly one pixel from each row/column and ensure the deletion is continuous to maintain the shape of important foreground contents.

# Algorithm
1. Without loss of generality, suppose we wish to shrink the *horizontal* size of the image by 1:

![](https://raw.githubusercontent.com/EvergreenTree/Seam-Carving-C-implementation/master/pic/fu/fu.jpg)

2. Taking the $l_1_$ norm of its gradient (central difference used here), define it as the energy of each pixel.

![](https://raw.githubusercontent.com/EvergreenTree/Seam-Carving-C-implementation/master/pic/fu/fu_gradient.jpg)

3. In order to get a "seam" with the least cumulative energy, Compute the cumulative energy of a pixel as [the minimum energy value of its adjacent pixels in the above row (i.e. upper-left, upper, upper-right)] plus [the energy value of itself]. Then compare the cumulative energy values in the bottom row of the image.

![](https://raw.githubusercontent.com/EvergreenTree/Seam-Carving-C-implementation/master/pic/fu/fu_energy.jpg)

4. This seam is labeled as follows:

![](https://raw.githubusercontent.com/EvergreenTree/Seam-Carving-C-implementation/master/pic/fu/fu_seam0.jpg)

5. Delete more seams (10 and 30 respectively):

![](https://raw.githubusercontent.com/EvergreenTree/Seam-Carving-C-implementation/master/pic/fu/fu_10.jpg)
![](https://raw.githubusercontent.com/EvergreenTree/Seam-Carving-C-implementation/master/pic/fu/fu_30.jpg)

6. Outcome

![](https://raw.githubusercontent.com/EvergreenTree/Seam-Carving-C-implementation/master/pic/fu/fu_10_new.jpg)
![](https://raw.githubusercontent.com/EvergreenTree/Seam-Carving-C-implementation/master/pic/fu/fu_30_new.jpg)

7. Other Examples
* lena (10 seams)

![](https://raw.githubusercontent.com/EvergreenTree/Seam-Carving-C-implementation/master/pic/lena/lena_10_central.jpg)
![](https://raw.githubusercontent.com/EvergreenTree/Seam-Carving-C-implementation/master/pic/lena/lena_10_new.jpg)

* lena (30 seams)

![](https://raw.githubusercontent.com/EvergreenTree/Seam-Carving-C-implementation/master/pic/lena/lena_30_central.jpg)
![](https://raw.githubusercontent.com/EvergreenTree/Seam-Carving-C-implementation/master/pic/lena/lena_30_new.jpg)



# Implementation
1. Files imglib.c and imagelib.h are copied from a [ppm IO toolkit](https://rosettacode.org/wiki/Category:Raster_graphics_operations) provided by Rosettacode. (It's recommended to use the codes here instead of the original version because that one have several typos and bugs)

2. Files seam_carving.c and seam_carving.h contain the functions.

3. main.c is the interface.

## Different Kernels for edge detection

* Central difference: Note -- after filtering with a 3*3 window, the picture size will shrink for each direction. As a result, we must enlarge (continuously) the margin by 1, in order to make the outcome to be the same size of the original picture.

* Sobel Operatior: The 3*3 filter is given by:

![](https://wikimedia.org/api/rest_v1/media/math/render/svg/848abd56e0e33cf402f01183bfe1f68a93fb34a9)

![](http://chart.apis.google.com/chart?cht=tx&chl=E=|L_x|%2B|L_y|)

Outcome:

10 seams with Sobel Detector (Compare with above)

![](https://raw.githubusercontent.com/EvergreenTree/Seam-Carving-C-implementation/master/pic/fu/fu_10_sobel.jpg)

![](https://raw.githubusercontent.com/EvergreenTree/Seam-Carving-C-implementation/master/pic/fu/fu_10_sobel_new.jpg)

30 seams with Sobel Detector

![](https://raw.githubusercontent.com/EvergreenTree/Seam-Carving-C-implementation/master/pic/lena/lena_30_Sobel.jpg)

![](https://raw.githubusercontent.com/EvergreenTree/Seam-Carving-C-implementation/master/pic/lena/lena_30_new_sobel.jpg)

# Comparison:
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
Insert seams with averaging its two neighbors who have the least energy. Furthermore, "Content Amplification" is mentioned in the reference (which is as simple as scaling larger and applying Seam-carving).

## interactive foreground/background area editing
The automatic-computed energy is usually not perfect, so it's helpful to adjust it manually, or with further modification, for example:
1. Face recognition (e.g. built-in in ImageMagick)
2. Mark manually with mouse (e.g. python-opencv, used in [Implementation of GrabCut](https://github.com/Orcuslc/GrabCut/blob/master/grabcut.py), co-authored with Orcuslc during undergrad)
3. Other energy functions, other than edge detection which is used here. e.g. Grabcut above (set foreground as 5 Gaussian clusters with EM), or as simple as Scaling energy as larger for pixels near the center, etc.