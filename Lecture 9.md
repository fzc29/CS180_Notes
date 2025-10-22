---
Date: "2025-09-30"
---
### Image Rectification 
1) one usage point of homography 
2)  panorama→ only rotation and no translation, then all the pictures are related by homography, simple warping 
	1) mapping each angled image onto a new mosaic imaging plane 
	2) or assume center image as the projective plane and map other images to that plane one by one and then blend 
	3) click on individual matching points 
3) when you add translation
	1) distance now matters, the geometry and how far the rays travel, since multiple rays might coincide, but one ray is behind the other 
	2) deep learning has enough parameters to allow for guessing all possible 3-D surfaces 
	3) exception:
		1) if your surfaces are super far away 
		2) if surface is flat 
			1) homography times homography is still a homography, then this would work with translation 
4) Gradients:
	1) 1 = edge, multiple = corner 
### Topic 2
1) 

> [!Note] To-Do
> - [ ] _thing_

