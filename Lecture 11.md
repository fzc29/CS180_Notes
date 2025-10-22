---
Date: "2025-10-07"
---
### Pinhole Camera
1) camera holds some relation to the world → rotation and translation → has its own 3D axis 
	1) Image plane (defined with a different coordinate system)
	2) focal length → distance from camera point (hole) to the image plane 
	3) each coordinate has a representation in the world coordinate system and the camera's coordinate system 
2) Point
	1) world → projected on the plane → becomes a 2D point 
	2) $X_c$ → $X_i$ 
		1) similar triangle formulas and the ratio between the sides of the triangles to find the x and y coordinates of the image 2D plane from the world coordinates 
		2) incorporating the z-coordinate into the x, y 
	3) plane → pixel 
		1) account for pixel density (pixel/mm) 
		2) account for aspect ratio through scalars ($m_x, m_y$)
		3) normally the origin is auto at top left corner, but in image plane, we want center to be origin 
### Project Matrix
1) figure out the difference between the extrinsic and intrinsic matrix 
	1) non-zero 4th row, so the result after the intrinsic is applied → we have need for the last row (1) 
2) extrinsic → transforms from world to camera 
	1) how i am situated in the world
3) intrinsic → transforms camera to pixel 
	1) what is the shape of the ray
4) Projection = combination of both → 3x4 matrix 
	1) intrinsic = 4 degrees of freedom + 1 (skew)
	2) extrinsic = 6 total (3 for rotation (???), 3 for translation (x, y, z))
	3) 11 total unknowns 
5) kinda can't go back from 2D→3D since we dropped the z earlier, not we lost it 
	1) to find the z → could be anything along the line = ray 
	2) smaller the focal length, the more spread out the ray is; longer focal length = straighter and direct the ray 
	3) how we define the ray 
		1) Ray is in 

> [!Note] To-Do
> - [ ] _thing_

