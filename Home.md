## Graphics programming help desk


### 1. Standard texture

AO — Ambient Occlusion
Grayscale map describing small-scale shadowing in creases, corners and cavities.
Used to add contact-shadow detail.

AO / Rough / Metal — ORM
Three material channels packed into one RGB texture:
- R = Ambient Occlusion
- G = Roughness
- B = Metallic

Diffuse — Albedo / Base Color
The actual surface color, without lighting or shadows baked into it (ideally).

Displacement — Height Map
Represents surface height. Can physically displace geometry or be used for parallax mapping.

Normal (DX) — DirectX Normal Map
Stores surface directions for lighting calculations. Uses a particular green-channel orientation convention.

Normal (GL) — OpenGL Normal Map
Same purpose as DX, but the green (Y) channel is inverted relative to the DirectX convention.

Rough — Roughness
Controls how rough or smooth the surface appears.
- Black = smooth / sharp reflections
- White = rough / blurry reflections
