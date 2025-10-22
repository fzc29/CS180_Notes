---
Date: "2025-09-04"
---
### Image Formation
1) Pixel arrays 
2) rolling shutter
	1) start at the top and scans till the bottom right corner 
		1) causes fast moving things to be captured weirdly
		2) each pixel has different time stamp 
		3) TV works similarly before → imprints pixels line by line 
	2) Saccadic Eye movement
		1) our eyes scans a picture in a more random/sophisticated pattern 
		2) only the place we are focusing on is clear, but we shift our attention fast enough that the we feel like we see everything in focus 
		3) humans ~ 200 degrees FOV 
### Eye
1) retina has photo-receptors = "film" → contains the rods and cones with different activation ranges 
	1) rods = grayscale brightness (super sensitive - night vision), cones = color (needs a lot of light to be activated)
	2) theory for vision problems → office setting = both rods and cones are active, not suppose to be since neither get any rest
	3) compression happens naturally since blind spot can't be too big 
	4) light comes from the bottom (nerve layer → rods/cones)
	5) all the info bundled up into the optic nerve (blind spot) to get info to brain 
2) density of receptors is uneven 
3) ![[Screenshot 2025-09-04 at 1.12.06 PM.png]]
	1) in the most center, spike @fovea = most cones = high resolution color visison
	2) rods tapers off more at the end 
4) Visible spectrum 
	1) human eye is sensitive to from about 400 - 700 nm of the electromagnetic spectrum
	2) ^spectrum is where sum radiates the most EM energy (peak), basically adapting to the most visible frequency of photons on the planet = sun 
	3) also range of light most visible underwater (evolutionary optimization) 
### Physics of Light 
1) Sources 
	1) lasers = very focused singular frequency 
	2) daylight = pretty uniform with some more blue 
	3) lightbulb = mostly low frequency 
2) Reflectance 
	1) any non light emitting object
	2) the color we see is what is **Reflected** but entire spectrum hits the object with most colors absorbed
3) RGB → SML (short medium long frequencies)
	1) ![[Screenshot 2025-09-04 at 1.25.59 PM.png]]
	2) cones are focused on a specific frequency range (not a color like RGB)
	3) 3 types of cones = trichromat 
		1) colorblind = missing one of the cones 
			1) Deuteranopia (M), Protanopia (L), Tritanopia (S) 
			2) men more likely to be colorblind since X chromosomes has M/L  
	4) Rods and cones = *FILTERS* on the spectrum 
		1) each cone can be represented by a number, then those 3 numbers = should be able to represent any color
		2) "curve fitting" = linear combination of S, M, L curves 
		3) **lossy process**
4) Color
	1) some way to define the frequency spectrum of light and capture the continuous property
	2) ![[Screenshot 2025-09-04 at 1.40.52 PM.png]]
	3) fit a gaussian 
		1) mean = hue → what general color, more blue or red, which wavelength is does this light center around 
		2) variance = saturation → transparency of color, more spread out means less intensity for the center, color on either side kinda cancels out and 
		3) area = brightness → higher density = more power/energy = brighter stimulus to eye 
5) color constancy 
	1) brain takes in context → wired to account of luminance (how much light is present) 
	2) interpret the object as the same no matter how much light is on the object 
	3) *issue for computer* → would see just color as fixed without processing context 
	4) Limits
		1) brain can only hold constancy to a range → if completely invert colors or too much color filter → wired for daily life 
	5) Camera 
		1) will look more yellow or blue than what the eye interprets since it doesn't account of luminance
		2) has color balancing to mimic color constancy 
			1) find something white and manually normalize relative to that 
		3) automatic (AWB)
			1) grey world = force average of all pixels of scene to be grey 
			2) white world = force brightest object to be white 

### Camera 
1) contains 3 sensors (RGB) 
	1) use to be prism with 3 plates for each color and stack plates at the end to "combine" RGB
2) Image representation 
	1) 3D matrix (x, y, b) 
		1) pixels = x, y
		2) b = R, G, B amounts 
	2) ![[Screenshot 2025-09-04 at 1.57.58 PM.png]]
	3) Bayer Filter 
		1) **missed this part** 
	4) Light projection (additive) = RGB = combine = white 
	5) Paint (subtractive) = Yellow, Cyan, Magenta = combine = black 
	6) are secondary colors of each other ^^ 
	7) 



> [!Note] To-Do
> - [ ] project 1

