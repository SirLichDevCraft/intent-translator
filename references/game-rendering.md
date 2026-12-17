# Game rendering

Pick a camera view that exposes the problem and a second view that might reveal a regression. Preserve the intended style. Realism in a painted world can mean believable scale, consistent light direction, and convincing contact while retaining simplified shapes.
Identify which cue is missing
- Props float. Check pivots, terrain intersections, scale, and collision offsets. If geometry touches but shadows detach, inspect shadow bias, cascade coverage, and light direction. Lower bias cautiously and look for self-shadow artifacts at grazing angles. Ambient occlusion can reinforce nearby surfaces but cannot fix misplaced geometry.
- Surfaces look plastic. Compare materials under a moving light. Check texture color space, normal orientation, roughness range, and reflections. Keep data maps in the expected linear space. Give wood, stone, and metal distinct responses before increasing texture resolution.
- Interiors feel flat. Inspect exposure and the balance of direct and indirect light. If corners lack bounce, compare baked lighting for static sets, probes for moving objects, and dynamic global illumination for changing scenes. Choose according to engine support, scene motion, target hardware, and measured cost.
- Water feels like glass. Check shoreline transitions, depth cues, reflection direction, and the scale of ripples relative to the player. Align normal motion with wind or current. Use depth-based absorption where depth is available. Check transparent sorting and missing offscreen reflections before choosing a more expensive shader.
- 2D scene lacks depth. Start with overlap, silhouette, value grouping, and consistent contact shadows. Add restrained parallax only where layers represent different distances. Preserve pixel alignment and sprite readability.
Check the moving result
Lock exposure for diagnostic comparisons when possible, then restore normal adaptation. Walk from light to shade and orbit reflective objects. Watch for shimmer, popping, halos, disappearing reflections, and unreadable hazards. For browser games inspect canvas resolution relative to CSS size and device pixel ratio. Check resizing and lower-powered devices.

Compare frame times on the same path with each costly effect isolated. If reducing render resolution helps, investigate pixel cost, overdraw, and post-processing. If it barely helps, inspect scene submission and simulation. Keep the least expensive treatment that delivers the visible cue at play distance. Record any difference between a still image and actual movement.
Decision example
If a night scene feels washed out, compare the same frame with fixed exposure and with automatic adaptation. If the sky dominates the exposure calculation, adjust metering before darkening every material. Verify that enemies remain readable when entering a lit doorway.


