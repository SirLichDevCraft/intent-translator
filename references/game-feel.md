# Game feel

Define one repeatable player action. Record the input, the first simulated response, the first visible response, and the moment control returns. Compare successful and failed attempts. This separates intentional anticipation from latency or unclear feedback.
Translate the complaint
- Movement feels floaty. Determine whether the problem occurs during acceleration, braking, airborne steering, the apex, or landing. Plot speed and height over time. If the jump already clears the intended gaps, try landing compression and sound before changing gravity. Changing gravity also changes level traversal.
- Attacks lack impact. Compare contact time with damage, reaction pose, sound, particles, and camera response. Align feedback to the confirmed event. Give misses a distinct cue. If adding a brief pause, decide which clocks stop and continue sampling inputs. Keep networking and authoritative simulation consistent.
- Controls feel unfair. Inspect input expiry, collision shapes, telegraph visibility, recovery windows, and camera occlusion. If near-edge jumps are consistently missed, test a short grace period after leaving a ledge. If early presses disappear before landing, test buffering. Consume each press once and reset on respawn.
- Camera feels uncomfortable. Compare motion with shake, follow lag, and dynamic field of view individually disabled. Keep an aim reference stable. Apply bounds near walls and provide reduced motion options. Avoid concealing latency behind heavy smoothing.
- Online actions feel delayed. Separate local presentation from server confirmation. Show immediate reversible feedback where appropriate. Confirm consequential outcomes against authoritative state. Check reconciliation after packet delay and avoid replaying sound or rewards on correction.
Tune one variable at a time
Use existing design references or player feedback to select the direction. Keep a short replay including a quick tap, held input, reversal, and interruption. Compare keyboard, touch, or controller paths that the project supports. For browser play, check focus loss, stuck keys, scrolling, pointer capture, and return from a background tab.

Replay at different frame rates and check input-to-action timing, reach, recovery, and missed actions. A more dramatic animation may make precise play harder. Check both a first-time attempt and repeated play where effects accumulate. Report observed timing separately from judgments about satisfaction. If presentation achieves the goal, leave balance values alone.
Decision example
If a dodge feels late, step through a replay from button press to the first evasive frame. When the simulation starts on time but the pose stays neutral, advance the silhouette change and keep the existing invulnerability window intact.


