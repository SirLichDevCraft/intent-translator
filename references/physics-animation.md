# Physics and animation

Separate the simulated body, rendered pose, and camera. Disable presentation offsets temporarily in a test scene. If the collision path is correct, change pose or camera first. If the trajectory is wrong, fix the simulation before matching animation to it.
Establish timing and ownership
Check units, world scale, timestep, integration method, and which system writes each transform. Apply continuous forces in the physics update according to the engine's units. Apply one-shot impulses once per event. Avoid multiplying by elapsed time twice when the engine already integrates forces. Interpolate render poses between simulation states when needed and reset interpolation on teleports.

For fast objects crossing thin surfaces, compare distance traveled per step to collider thickness. Check collision layers and shape placement before enabling continuous collision detection or targeted substeps. Inspect frame stalls and catch-up behavior. Unbounded work after a stall can create further stalls.
Example — believable driving
Record a straight launch, a brake test, a constant-radius turn, a slalom, and a bump. Decide which existing lap times and handling traits should remain.
- Instant sideways changes. Inspect lateral velocity and tire slip. For arcade steering, a bounded steering rate or speed-dependent curve may suffice. For a tire model, inspect how combined acceleration and cornering share available grip.
- Rigid appearance with good handling. Add bounded visual pitch and roll from acceleration. Keep the collider and horizon stable. If grip distribution itself feels wrong, inspect center of mass and axle loads before changing tire coefficients.
- Bounces repeatedly. Check suspension travel, spring stiffness, damping, and wheel contact. Compare settling after a single bump. Excessive damping can prevent wheels following uneven ground.
- Steering feels late. Compare raw input, filtered input, wheel angle, yaw, and camera motion. Remove unnecessary stacked smoothing before changing grip.
Animation checks
For sliding feet, compare stride length to ground speed and decide whether root motion or the controller owns translation. Blend at compatible contact phases. Apply foot placement after the base pose within plausible joint limits. Verify slopes, sudden stops, turns, and interrupted transitions. In 2D, review sprite pivots and contact frames before adding in-between frames. Compare the same inputs at low and high render rates and inspect collision alignment throughout.
Decision example
If a character shakes only while the camera follows, compare the camera target against both the raw physics pose and the interpolated render pose. Sample the rendered target after its update and check abrupt turns before changing joint stiffness.


