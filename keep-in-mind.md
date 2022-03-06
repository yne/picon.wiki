# Rendering inconsistency

Windows and MacOS font rendering are not consistent with they SVG rendering when glyph paths are overlapping.

|OS            |overlay algorithm|preview|
|----------    |---------|-------|
|SVG(reference)|         |![SVG](https://user-images.githubusercontent.com/5113053/156922398-5e20d7bf-4596-43a8-a956-31818ce0fd29.png)|
|Linux/Chrome  |if inverted = XOR|![Linux](https://user-images.githubusercontent.com/5113053/156921770-2fdedd12-5629-4f8b-9b00-0246ec44d374.png)|
|Android/Chrome|if inverted = XOR|![Android](https://user-images.githubusercontent.com/5113053/156921820-033f73fc-d42d-4a2b-be58-1e425e27c110.png)|
|IOS/Safari    |if inverted = XOR|![IOS](https://user-images.githubusercontent.com/5113053/156921832-1084f158-d3da-428f-925b-6e51134fa8ae.png)|
|W11/Chrome    |XOR|![W11](https://user-images.githubusercontent.com/5113053/156921783-bec925c5-1508-40f9-bee3-34fbcad07e8b.png)|
|MacOS/Safari  |if inside = XOR|![MacOS](https://user-images.githubusercontent.com/5113053/156921798-8f4991ca-2faf-44b9-889b-98429eaea36b.png)|

You can test your own platform using the [#debug](https://yne.fr/picon/list.html?solid#debug) glyphs

# OTF minimum grid

The minimum OTF grid size is 16x16 (which is why picon use a 16x16 grid while being designed for 8x8 rendering)

# half-pixel positioning

To stay sharp at 8px, half-positioning (16x16 grid) might be required.
For example, a triangle edges will become blurry if it vertex land between 2 pixels.

Solution: the vertex, is placed in the middle of the pixel:

![image](https://user-images.githubusercontent.com/5113053/156922067-031f2326-f2ba-4efd-ac1f-c2c0fd969209.png)

Picon keep a 8x8 SVG grid since floating-point coordinate are possible in SVG.
This allows most coordinates to stay on 1 digit [0-8] those, saving space.

# Icon Orientation

[Some icons](https://www.google.com/search?q=edit+icon&tbm=isch) use the same orientation,
while [some others](https://www.google.com/search?q=syring+icon&tbm=isch) don't.

Solution: use the same orientation (top-right bottom-left) for all icons.
And remember that some of them will have a smaller icon at they side

![composition](https://user-images.githubusercontent.com/5113053/156923453-2a1f0531-931a-438a-864b-3723adcae67a.png)


# International

The following icon might be considered as "upstairs" but not for right-to-left reading countries:

![stairs](https://user-images.githubusercontent.com/5113053/156923918-4c4cd4cd-0dda-49a9-961c-b26f5eb2c946.png)

Solution: Use an arrow

![image](https://user-images.githubusercontent.com/5113053/156924245-6d6b5d0a-9859-4c8b-b418-feebab98472c.png)

