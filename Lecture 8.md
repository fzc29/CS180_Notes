---
Date: "2025-09-23"
---
### Image Transformations + Warping 
1) We can change the image size, domain → reshape the image
2) Global
	1) every coordinate is affected by the same Transformation Matrix (T)
	2) can be described by just a few numbers 
	3) Translation, Rotation, Aspect Ratio, Affine, Perspective, Cylindrical
3) Parametric/Global Warping 
	1) Scaling → uniform vs non-uniform
		1) $\begin{bmatrix}  a & 0\\ 0 & b \end{bmatrix}$ 
	2) 2-D rotation
		1) Shearing in different directions → picking it in a direction (3D rotation) 
4) Add a 3rd coordinate to every 2D point 
	1) makes everything a linear transformation and allows for matrix multiplication
		1) (x, y, z) → ($x/z$, $y/z$) 
		2) (x, y, 0) → point at infinity
		3) (0, 0, 0) → not allowed 
	2) translations are made easier 
5) Not Commutative 
6) Affine Transformations
	1) when combinations of linear transformations but origin isn't at 0,0 
	2) the homogenous coordinate z → will always be 1 → resulting z remains 1 (entire bottom row of T → [0 , 0, 1])
7) Projected Transformation (Homography)
	1) z doesn't remain 1
	2) ratios are not preserved 
	3) 3d space transformations 
### 
1) 

> [!Note] To-Do
> - [ ] 189
> -



