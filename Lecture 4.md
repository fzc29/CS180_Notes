---
Date: "2025-09-09"
---
### Pixels
* values are affected by a multitude of things: illumination strength/direction, surface geometry, surface material, nearby surfaces, camera gain/exposure

### Light
* Light Reflection (depend on surface)
	* specular → bounce off at incident angle
	* diffuse → bounces around at the surface ends up scattering in all directions
	* Lambertian Reflectance Model
		* some light through absorption = $(1- \rho)$  function of albedo 
			* white = all reflected, $\rho = 1$ 
		* remaining is diffused 
* intensity depends on illumination angle, more angle = less photons 
	* $I(x) = \rho(x)(S \cdot N(x))$
	* $S$ = directional source 
	* $N$ = surface normal 
	* $I$ = reflected intensity 
	* $x$ = location/point on surface 
### Sampling and Quantization 
*after we have reached the camera* 
* pixels = discrete values to represent continuous light
* sampling
	* assign discrete intensity values to each pixel
* quantization 
	* discretize into 0-255 levels 
* image formation 
	* $f(x, y) = reflectance(x, y) \cdot illumination(x, y)$
	* reflectance = [0, 1] illumination = [0, inf]
	* our brightness needs to fit into range of 0-255, but illumination can be arbitrary large 
		* **dynamic range issue**
		* classic solution = long exposure 
			* gets the darkest things, everything that too bright gets clipped to 255
		* short exposure = gets the brightest things mapped to the image 
			* darker things get clipped to 0 
		* both are ways of compression methods 
* HDR (High Dynamic Range)
	* takes multiple exposures of the same scene and layer them together to withstand or be able to represent the huge range of brightness that exists 
* at the end of the camera, too many things happen for it to no longer be an accurate representation of photons like photometer 
* Power Law Transformation 
	* $s = cr^\gamma$
	* $r$ = input grey levels, $s$ = output grey levels 
	* $\gamma$ = __ , change to make image look better 
* Basic Point Processing, Fourier Transforms (use logs), Contrast Stretching (expanding dynamic range of middle range, increase contrast, compress edges to compensate) 

### Image Histograms 
*histogram of pixel brightness values*
* Range = [0, 255]  → array of 255 numbers, each number representing the amount of pixels at that brightness 
* if a history is bunched together = small dynamic range (can use contrast stretching) 
* location of histogram clustering tells you where most of the brightness is centered 
* a very uniform histogram = we are using all of our pixel real estate and getting a relatively good image distinction and clarity → want to force the histogram to become uniform 
	* **histogram equalization**
	* create a transform function to make it uniform 
		* using a cumulative histogram, we want it to be linear 
		* $s = T(r)$
		* $T$ = original cumulative distribution 
		* take all your pixels into the cumulative functions and spread the output across [0, 255]  *how????*
	* **histogram matching**
		* take 2 images and their corresponding histograms, force one histogram to match the other 
		* can also add some gaussian approximation for better results

### Point Processing
*looking at each pixel independently*
* the above techniques (histograms) 
* limited → doesn't take any spatial information, if you scramble the pixels, you get an equal histogram nothing you can do with it 

### Sampling and Reconstruction 
* sample representation = 
* 1D example = digital audio 
	* slow frequencies = low pitch 
	* high frequencies = high pitch 
	* record sound → Digital/Analog converter → stores in bits (CD) → stereo uses A/D converter → speaker plays audio 
* taking a sine wave → get discrete points → reconstruct by connecting the dots
	* sampling rate = super crucial for reconstruction
		* depending on converter → aliasing = signalizs "traveling in disguise as other frequencies" 
			* under or over fitting → plays wrong frequencies 
	* Aliasing = video 
		* bad shutter speed → wheels/illusions may appears to look like they are forming patterns or going into different directions 
		* human eye has some auto anti-aliasing 

### To do 
> [!Note] To-Do
> - [ ] project 1

