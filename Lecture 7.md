---
Date: "2025-09-18"
---
### Image Filters 
1) Get filters through → Fourier Transform and High+Low Pass filters (equivalent) 
2) Bandpass filters 
	1) Gaussian pyramid → decomposition of the visual signals by frequency where base image has all the frequencies and peeling off the highest frequencies as you iterate down and the lowest frequencies are present in the very last image 
		1) sum of frequencies 
	2) want → each layer only has a set range of frequency and they don't sum 
	3) subtract current layer image by the next layer's image but scaled up to the same size 
	4) grey image = about zero (white positive, black negative)  → show an image with both positives and negatives 
3) Gaussian Stack 
	1) images don't change size 
	2) filter must change per image (increase in size)
4) Gaussian pyramid 
	1) images get smaller
	2) filter can stay the same 
5) Laplacian Pyramid 
	1) original image isn't in there → needs to reconstruct 
	2) collapse the pyramid to get the original 
	3) these are just band frequencies → can go on forever and we cut if off with the lowest frequency band of a gaussian band 
	4) need the lowest frequencies (only has one set of frequencies from gaussian) as the base and then sum the rest of the laplacian images to reconstruct the original image 
	5) filtering high frequency before scaling down → should have no loss in information and should reconstruct exactly the original image 
6) application: Monalisa 
	1) horizon line = height of the "photographer"
	2) eyes
		1) highest frequency → looking at you vs. lowest frequencies → looking to the sides 
	3) mouth 
		1) high → stern vs. low → smiling 
### Blending
1) Stitching 
	1) slowing fade one into the other, ontroduce a 4th channel ($\alpha$) → tells how much much sides pixel used either image
	2) need to find optimal window size (large enough) to avoid seams
	3) AVOID seams and ghosting 
		1) conflict possible→ bigger than size of largest prominent feature, but less than 2 \* size of smallest prominent features 
		2) only a certain subset of photos would work 
	4) Optimal Windo
		1) Natural cast to Fourier Domain, make image frequency an octave 
2) Procedure 
	1) if frequency spread is too wide → split into band-pass filters (laplacian) 
		1) create stack of both images 
		2) gaussain stack of alpha 
	2) blend each level separate the stack (collapse the pyramid)
	3) resulting laplacian stack
	4) collapse 
	5) lots of blending at the lowest level 
3) Mask
	1) determines how the blend happens 
	2) start with alpha mask and throw it in gaussian pyrmiad and output natural blend 
	3) linear interpolation, multiple by mask on one end and then 1-mask on the other image 
4) 2-band blending 
	1) don't down sample but use two bands of frequency 
	2) 2 images of same size, one is low pass filter, other is high pass filter 
	3) blend just low frequencies then add with the regular high pass filter (linearly) 

### Review
1) smoothing filters
	1) gaussian
	2) remove high frequency 
	3) all of these → can't be negative (doing a weighted average), values sum to 1 (if constant area then everything should be at the same level)
2) Derivative filters 
	1) gaussian derivates (sobel), finding edges
	2) can have negative values (must have negatives → blacks or some relative low)
	3) values sum to 0 → if constant region, there are no reactions to the filters since no "changes", so derivative = 0
3) Template Match
	1) zero-means → fastest 
	2) L2 distance (Sum of squared diffs) → depends on absolute brightness of the pixel 
	3) normalized cross correlation → slowest but invariant to local density and contrast 

### Denoising 
1) just doing plain gaussian filters will cause signal to be lost together with the noise → low pass filter wouldn't work too well here 
2) use Median Filtering → operates over a window and select median value → must sort so is not linear and can't use convolution 
	1) really slow but better results 
3) blurring comes from averages that are applied to edges 
	1) want gaussian to be variant as it comes across different parts of the images 
	2) Bi-lateral Filter → updates the gaussian filter depending on what the current part of the image it is looking at 
	3) not linear, filter is data dependent 


> [!Note] To-Do
> - [ ] _thing_

Previous: [[Fall 2025/CS180/Lecture 6|Lecture 6]]
