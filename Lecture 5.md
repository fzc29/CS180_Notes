---
Date: "2025-09-11"
---
### Anti-Aliasing
* Solutions
	1) more sampling 
		* more mega-pixels → not sustainable, delays the inevitable
	2) force better data 
		* limit data to not include higher frequencies (controlled data manipulation)
		* make sample less wiggly 
		* will loose some information, but better than having aliasing (misinterpretation)
* Real World Applications
	1) lowpass filters (audio) 
		* remove high frequencies, leaving only safe low frequencies 
		* choose lowest frequency in reconstrution 
		* use *Nyquist-Shannon* Sampling Theorem → determines the minimum sampling rate required to accurately reconstruct an original continuous-time signal from its discrete samples
		* filter must exist when capturing sound (before A/D converter) and when converting back to sound (after D/A converter) 
* Smoothening out signals 
	* 1) moving average 
		* define a new function by averaging over a sliding window 
		* add weights to our moving average 
		* take first n values, find average, save that first average, increment by 1, take n values start at 1, find average, save value, repeat till reach the end
		* Improvements:
			* use a gaussian like weight [... 0, 1, 4, 6, 4, 1, 0 ...]
			* **Gaussian Filter**
				* ![[Screenshot 2025-09-11 at 1.08.33 PM.png|200]]
				* $\sigma$ = standard deviation, determines the extent of smoothing
					* larger = more blurring, more smoothing, more outlier frequencies are removed 
					* if variance is infinite → gaussian is flat 
				* physical size of filter (*kernel width*) = how big the mask is
					* if it is too small for gaussian, will cut off the gaussian and lead to a box filter again 
					* if kernel too big = wasted operations since all edges are going to be 0 
					* GOAL = cut off gaussian just enough → ==set filter half-width = 3$\sigma$==
	* 2) Image filtering 
		* take a mask
		* dot product and record that in central pixel 
		* **Cross Correlation** 
			* $G =  H \star F$
			* ![[Screenshot 2025-09-11 at 1.02.02 PM.png|300]]
		* Linear Transformations
			* $\begin{bmatrix} 0 & 0 & 0\\  0 & 1 & 0 \\ 0 & 0 & 0  \end{bmatrix}$ Identity Transformation (same image as before, ignoring the edges for now)
			* $\begin{bmatrix} 0 & 0 & 0\\  0 & 0 & 1 \\ 0 & 0 & 0  \end{bmatrix}$ Shift Image left by 1 
### Cross Correlation vs Convolution 
1) Cross Correlation 
	* ![[Screenshot 2025-09-11 at 1.15.00 PM.png|300]]
	* ![[Screenshot 2025-09-11 at 1.15.56 PM.png|200]]
2) Convolution 
	* ![[Screenshot 2025-09-11 at 1.15.33 PM.png|300]]
	* ![[Screenshot 2025-09-11 at 1.16.28 PM.png|200]]
	* filter flips both horizontally and vertically before being applied to the image (also a type of CC)
	* Features 
		* Commutative (not true in CC)
			* conceptually no difference between the signal and filter, either order works
		* Associative (not true in CC)
			* can convolve all filters together and just apply final combination together, in CC, would need to apply correlation once per each filter 
			* saves a lot of computation and space
	* Gaussian Convolution = very easy since is already symmetric so no need to flip 
		* Gaussian $\star$ Gaussian = Larger Gaussian
	* Convolution Neural Networks → can't transfer between packages if they use different methods 
3) Image Half-Sizing 
	1) Sampling less → bad sampling will cause aliasing  
	2) Gaussian Pre-filtering 
		1) amount of gaussian depends on amount of sub-sampling 
		2) pre-filtering gets rid of the lossy resolution 
		3) image pyramid = iterative pre-filtering + sampling (resize) 
			1) *Gaussian Pyramid* → precursor to wavelet transform 
	* similar issue in Convolution Networks 
		* add pre-filtering to prevent aliasing 

### Partial Derivatives 
1) Derivatives
	* rate of change
2) Convolution Grid = derivative approximation 
	* $\begin{bmatrix} -1 & 1\end{bmatrix}$  X-derivative 
	* $\begin{bmatrix} -1\\ 1 \end{bmatrix}$ Y-derivative 
3) Gradient 


> [!Note] To-Do
> - [ ] project 2

