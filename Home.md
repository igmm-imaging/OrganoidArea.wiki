**Use-Case:** This ImageJ (Fiji) macro was written to quantify areas of organoids from images acquired on EVOS system. The images are, however, 'screen captures' with scale bars overlayed on them. So whilst the images are not calibrated, we can use the information from the overlayed scale bar to calibrate it in the macro.

**Input:** The macro expects a single-channel greyscale image 

**Macro Structure:** First, using information from the overlayed scale bar, we calibrate the image to be a certain number of microns per pixel (in this case it's 1000 microns per 444 pixels)


`run("Set Scale...", "distance=444 known=1000 unit=microns");`

The user is then asked to threshold the image and to proceed when happy.

`run("Threshold...");`
`waitForUser("Complete thresholding then press OK");`

The 'Analyse Particles' functionality is then used to detect objects (organoids). Here, it is set to be objects of atleast size 10,000 and above (in pixel units)

`run("Analyze Particles...", "size=10000-Infinity pixel add");`

Now organoids of these dimensions are added to the ROI manager. The next step is for the user to select the organoid of interest. This is relevant to this problem because not all detected organoids are shown in full in the image, so the user needs to define which organoid they would like to analyse.

`waitForUser("In ROI manager, select organoid of interest");`

The macro then sets the measurements of interest to be area, perimeter
`run("Set Measurements...", "area perimeter limit redirect=None decimal=3");`
`run("Measure");`

**Output:** The user is given with the image name and the corresponding organoid size in the Log window.