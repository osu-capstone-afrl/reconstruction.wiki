

## About Dream3D:
> DREAM.3D is an open source, cross-platform and modular software package that allows users to reconstruct, instantiate, quantify, mesh, handle and visualize multidimensional, multimodal data. 
> <br>_from: https://github.com/BlueQuartzSoftware/DREAM3D_

![Dream3D Logo](https://github.com/BlueQuartzSoftware/DREAM3D/blob/develop/Documentation/ReferenceManual/1_UsingDREAM3D/Images/DREAM3D.png)



## Pipeline Design for Masking (1st Pass)

1. Load Image
2. Convert to GrayScale (averaging)
<br>This lets us deal only with the average 'brightness' of each pixel instead of three values (RGB) per pixel.

![image](https://user-images.githubusercontent.com/44533530/112574765-5dff0580-8dc5-11eb-8e79-c93fca18fef7.png)

3. Filter: `Otsu Multiple Thresholds`
<br>A special filter which finds the Histogram Peaks of the image and assigns each pixel to one of the peaks.
<br>We may also set the number of peaks to fit onto the histogram.

![image](https://user-images.githubusercontent.com/44533530/112574808-7707b680-8dc5-11eb-846a-ccfd8a874cd8.png)

4. Filter: `Threshold`
<br> Now we build a mask of the _foreground_ using our new otsu-segmented image.
<br> Ex: If we fit 4 peaks, we could threshold it such that we only 'select' or 'flag' the brighter two peaks'

![image](https://user-images.githubusercontent.com/44533530/112574831-82f37880-8dc5-11eb-932c-6b49e46a92bb.png)

5. Segment Features (Scalar)
<br> Using our new _foreground_ mask, we create an special `feature` object which allows Dream3D to group blobs of pixels that have the same value. Thus, we can group pixels that are in our mask and recognize them as 'objects'

![image](https://user-images.githubusercontent.com/44533530/112574857-90a8fe00-8dc5-11eb-89c8-c4fa2b1dd9f1.png)

6. Filter: Surface Features
<br> Now we inspect the features identified and detect which ones touch the edges of the picture. Store this info for later use.

7. Find Features Sizes
<br> Calculate how many pixels are in each blob of pixels remaining.

8. Threshold (Advanced)
<br> Using two pieces of info, we pick which blob of pixels to keep and save in our mask.
<br> (1) Which blobs did NOT touch the edge of the picture and (2) blobs that are greater than 10000 pixels. 
<br> We can do this because we know our part is centered in the photo and will be very large! 

![image](https://user-images.githubusercontent.com/44533530/112574884-9a326600-8dc5-11eb-97cc-faff05c3ee35.png)

9. Create Element Array & Replace Value in Array
<br> Apply the grayscale-based mask we've created to the original image.
10. Image Writer
<br> Save the resulting image! 

![image](https://user-images.githubusercontent.com/44533530/112574897-a4ecfb00-8dc5-11eb-9ac7-42939e14db1c.png)

