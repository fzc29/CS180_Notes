---
Date: "2025-09-16"
---
### Review: Filtering 
1) Mathlab → filter2 vs. conv2 
	1) Full → when everything that is touched is calculated 
	2) Same → some hallucination, but keeps the image the same size
		* convolutions at the boundaries can't be trusted 
		* assume they are 0's, clip to black, wrap edge, blur edge, reflect edge etc.
	3) valid → only returns the essential parts computed without padding
### Fourier Domain 
1) display the 2 different images simultaneously → exist in different frequencies 
	* We perceive frequencies differently 
	* Campbell-Robson Contrast sensitivity curve 
	* ![[Screenshot 2025-09-16 at 12.53.55 PM.png|250]]
	* vary frequency (X) and magnitude (Y) of sine wave 
	* humans are much more sensitive to mid-frequencies., desensitize to very low and very high frequencies 
2) 2 Images → explanation 
	* Far away: don't see high frequencies 
	* Close up: don't see low frequencies 
3) albedo is high frequency, illuminance is low frequency (also gives a lot less info and humans don't capture the change very well)

### Math-y part 
1) changing basis → by sine waves of different orientation and frequency 
	1) no loss of information, only changing how we represent the info 
2) Fourier Idea → rewrite any function as a sum of sines and cosines of different frequencies 
3) Reduced down to only using sine waves $$Asin(\omega x + \phi)$$
	* Degrees of Freedom = 3 
		1) A = magnitude (controls height and brightness)
		2) $\omega$ = frequency (controls fast vs slow signals) *special treatment below*
		3)  = phase shift ()
4) ![[Screenshot 2025-09-16 at 1.05.53 PM.png|300]]
	1) holds a specific $A$ and $\phi$ at every $\omega$ from (0, infinity) 
		1) $F(\omega) = R(\omega) + iI(\omega)$
	2) make F a complex number with $A$ as the distance and $\phi$ as the angle 
		1) $A = \pm \sqrt{R(\omega) ^2 + I(\omega)^2}$
	3) at 0 frequency → spike from shift 
	4) ![[Screenshot 2025-09-16 at 1.16.14 PM.png|350]]
	5) FOURIER TRANSFORM (FT) 
		1) ![[Screenshot 2025-09-16 at 1.17.16 PM.png|350]]
	6) INVERSE FOURIER TRANSFORM (IFT) 
		1) ![[Screenshot 2025-09-16 at 1.17.56 PM.png|350]]
	7) Math  
		1) ![[Screenshot 2025-09-16 at 1.19.05 PM.png|350]]
		2) **ABOVE = 1D FT** 
5) $F(X, Y)$ 
	1) frequency now has an orientation → $\omega$ is a vector 
	2) when we add as many frequencies as pixels in the image = perfect reconstruction 
	3) used for signal/image compression 
6) Fourier Analysis 
	1) Fourier spaces can be directly added 
	2) amplitude spectrum → how many edges of each frequency that exists
		1) each "line" represent some specific frequency in the image (the number of lines in a specific direction) 
		2) vertical lines in amplitude spectrum of Fourier space = horizontal edges (vice versa)
		3) captures the different frequencies and distributed and allows you to compute statistics over the image overall
		4) localized in frequency space is distributed in image so changing one small thing will alter pieces all over the image 
		5) closer to center = low frequency, higher radius = higher frequency 
	3) phase spectrum → tells you the placement of those edges  
		1) controls relative placement

### Convolution Theorem 
1) FT of the convolution of 2 functions = product of their Fourier transforms 
	*  ![[Screenshot 2025-09-16 at 1.34.52 PM.png|100]]
	* ![[Screenshot 2025-09-16 at 1.35.23 PM.png|120]]
2) Convolution in *spatial* domain = Multiplication in *frequency* domain 
	* $f(x, y) \star h(x, y) = g(x, y)$
		**equivalent**
	* $|F(s_x, s_y)| \times |F(s+x, y_y)| = |G(s_x, s_y)|$
3) Discrete → will cut off the $sinc$ function at some point, but no natural way to cut it off 
	1) optimal lowpass = box filter in frequency domain (Fourier Space) = $sinc$ function in spatial domain 
	2) approximating the $sinc$ filter → lossy and aliasing 
		1) use gaussian approximation → stable and resilient operation 
		2) gaussian → FT → still a gaussian 

### Application: Hybrid Images 
1) 



> [!Note] To-Do
> - [ ] _thing_

Previous: [[Fall 2025/CS180/Lecture 5|Lecture 5]]
Next: [[Lecture 7]]
