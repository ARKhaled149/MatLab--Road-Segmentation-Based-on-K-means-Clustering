# MatLab--Road-Segmentation-Based-on-K-means-Clustering

Simple road segmentation based on K-means clustering using MatLab.

A MATLAB script that separates the road from its surroundings in a single photo. It crops the image to the road area, clusters the pixel colours with K-means (four fixed starting centres), keeps the cluster that covers most of the image as the road, and cleans the mask with a mode filter and a median filter. It was written as Mini Project 1 (`Mini_Project_1.m`).

![MATLAB figures of every processing stage](All%20Images.png)

## Task

1. Read the image.
2. Find a suitable pre-processing step to help with the road segmentation (might need to see the segmentation mask output first).
3. Use 4 clusters as initial centers for the K-means algorithm with the following centers:
   `C = [100 100 100 ;128 128 128 ;175 175 175 ;255 255 255];`
4. Process the output of the K-means to retrieve an image back.
5. Find the cluster that represents the road.
6. Mask the road pixels and put it separately in a new image.
7. See the output and suggest a suitable post-processing step to improve the output.
8. Save the final output as a .png.

## Method

1. **Read** the input photo `4.jpg` and show it ("Original Image").
2. **Pre-processing: crop** the image to rows 143 to 286, the band that holds the road ("Crop Image").
3. **K-means clustering**: every pixel becomes an RGB vector; `kmeans(data, 4, 'Start', C)` runs with the four grey-level starting centres from the task.
4. **Back to an image**: the cluster labels are reshaped to the image size and scaled to 0 to 255 ("Clustered Image 1").
5. **Find the road cluster**: a mode filter (`modefilt`) smooths the label image, and the most frequent label (`mode`) is taken as the road.
6. **Mask the road**: pixels of that label are set to 255 and all others to 0 ("Post Processing").
7. **Post-processing**: a 5 x 5 median filter (`medfilt2`) removes the remaining speckle ("Median Filter").

The file also contains a hand-written `medianfilter` function for RGB images. It is not called; the comment in the code explains that the built-in `medfilt2` is used because the custom version works on three channels.

## Tech stack

- MATLAB
- Statistics and Machine Learning Toolbox (`kmeans`)
- Image Processing Toolbox (`modefilt`, `medfilt2`)

## Repository structure

```
.
├── Mini_Project_1.m   # segmentation script
├── 4.jpg              # input road photo
├── All Images.png     # screenshot of all result figures
└── README.md
```

## How to run

1. Open the repository folder in MATLAB with the two toolboxes above.
2. Run `Mini_Project_1.m`. It opens six figures: original, crop, clustered image, mode-filtered labels, road mask and median-filtered mask.

## Results

`All Images.png` (shown at the top) captures all six figures side by side. The final "Median Filter" figure shows the road as a clean white region with the lane markings and the roadside vegetation left out.

## Author

Abdelrahman Abdelrahman — https://abdelrahman.eu
