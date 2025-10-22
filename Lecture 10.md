---
Date: "2025-10-02"
---
### Feature Detector
1) Harris Detector
	1) look for a corner → take a patch and place in small regions across the image 
		1) flat → no change in any direction
		2) edge → no change along the edge direction
		3) corner → significant change in all director
	2) will detect locations with a lot of information 
	3) Process
		1) taken a region
		2) shift around (kinda like convolution format)
		3) compute L2/SCC per shift
		4) record error = "distance" for all shift within the window 
		5) look at resulting Error matrix → dark = low error, white = high error 
			1) center is always 0 since you are comparing with yourself 
		6) if there is a corner → we want max change → black center and white all around, the bigger the white, the bigger the difference and change 
	4) Complexity = $O(n^4)$ → 4 nested loop 
	5) Reducing Computation - Harris Detector is an optimization of above → reduces to 4 arithmetic operations 
		1) First order Taylor approximation for small motions 
		2) surface E(u, v) approximated by a quadratic form → find derivative 
		3) use derivative matrix M → compute the eigenvalues for categorize  
			1) use the ratio det(M) and trace(M) → another simplification 
		4) Also need the isolate the relative maximums → Non-Max Suppressed 
			1) too many data points, we only want the "cornerest" corners 
	6) Issues
		1) non-variant to image scale → throw into gaussian pyramid
			1) compute at all levels and only keep the strongest response (record which level it was found)
		2) feature selection with non-max suppression 
			1) without enough hard corners → not uniform across image when we just sort and keep top  
			2) adaptive non-maximal suppression → want spatially distributed points → sort points by non maximal suppression radius 
				1) DO AT END OF PROJECT (recommended by prof) AFTER EVERYTHING WORKS FIRST 

### Feature Descriptor - MOPS
1) MultiScale Oriented Patches
	1) multi-scale Harris corners sampling at 5x scale for a 8x8 oriented patch 
	2) take patch → put on every corner point → downsample (resize) → normalize to reduce bias (like luminace) → subtract mean of color, divide by variance of patch 
2) Automatic Feature Matching
	1) get points 
	2) put 8x8 patch around each point 
	3) find corresponding features
		1) compare each patch on both sides → use L2 norm, nearest neighbor, etc. 
			1) can make more robust by calling it on both sides 
			2) Speed-ups using Hashing, Trees, etc. 
		2) Feature-space outlier rejection 
			1) only check "similar" enough matched, use a threshold 
			2) find symmetry 
			3) Lowe's Trick = "if you can't decide between two men to marry, maybe you shouldn't marry either"
				1) there shouldn't be a discussion in the first place
				2) compare best neighbor to second best neighbor with a ratio → if huge difference then accept good match, reject any multiple "good" matches 
			4) EASY TO IMPLEMENT, RLLY NARROWS THINGS DOWN → find crucial points 
		3) Problem with L2 → not robust to outliers 
			1) ''Hajooooooom" any outliers greatly change L2 line of best fit 
			2) "iz ok, the business ppl can pay for it"
	4) good stays consistent, bad stuff should be different 
		1) only pay attention to the consensus 
		2) RANSAC = Random Sample Consensus 
			1) select 1 match → count number of inliers and outliers 
			2) repeat with random matches 
			3) pick the match choice with the most number of inliers
	5) Homography
		1) RANSAC loop
			1) pick 4 feature pairs (random) 
			2) compute homography H
			3) compute inliers → agrees with chosen H, apply H to correspondence point and see if the predicted point' is within 2 pixels of the correct location 
			4) repeat above
			5) keep the largest set of inliers 
			6) re-compute least squares H estimate on all of the inliers for final homography 


> [!Note] To-Do
> - [ ] _thing_

