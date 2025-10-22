---
Date: "2025-10-14"
---
### Epipolar Geometry
1) Correspondence + Camera (Motion) = 3D structure 
	1) you can find the relationship between these points 
	2) estimate the depth of each pixel 
2) Generalized Case 
	1) Camera cans be anywhere 
3) pixel = ray; epipolar line = projection of ray onto another image 
	1) constraint = potential matches for a point p must align on the epipolar line from the reference image 
	2) epipole = location of the other camera in current image (optical center of other camera seen from current camera) 
		1) parallel image planes (2 eyes) → epipoles will be infinitely far away 
			1) can't see left eye from right eye
			2) why it is always horizontal → ??? 
			3) same thing simply shifting horizontally ??? 
		2) forward motion → epipole has the same coordinates in all images 
			1) perpendicular motion to the image plane 
	3) epipolar line must goes through the epipole (imagine this is the ray, and the origin is the epipole) 
4) Process
	1) factor out intrinsics 
		1) depends on what kind of rays you have
		2) focal lengths, aspect ratios, etc. 
		3) pick any point, make it a ray then assign it a depth of 1 → normalized image coordinate system 
	2) know both translation (t) and rotation (R)
		1) use earlier calibrated image the "identity"
		2) rewrite 2nd image in terms of coordinate system of reference image 
		3) we have 3 vectors → define the plane 
			1) find normal of the plane (cross product of any 2 vectors), then define where dot product = 0
		4) convert into matrix → cross product into skewed matrix format 
			1) essential matrix defines the entire set of possible planes 
	3) 5 degrees of freedom 
		1) we don't know the depth, we must estimate 
		2) rank 2 by skew matrix property, but also thats how the world works 
			1) 2 rank = 6 DoF - 1 for scale 
		3) if we knew depth, then we transfer through some other technique; goal to find correspondence to find depth 
	4) also works vice versa 
			1) if we know correspondences → resconstruct where camera is 
			2) we just need to solve for the fundamental matrix 
			3) 8-point algorithm (even though we only have 7 degrees of freedom)
	5) Triangular to get depth 
	6) Reprojection Error 
		1) minimize = linear de-scale 
5) Fundamental matrix = includes the intrinsics → in the image coordinate system 
	1) 7 degrees of freedom
	2) scaling factor on the fresnum ??? 
	3) 
### Topic 2
1) 

> [!Note] To-Do
> - [ ] _thing_

