# Audio and atmosphere

Translate an emotional goal into the information the player should receive. A quiet forest can suggest shelter or danger depending on which sounds are close, what lies beyond view, and whether the player hears a threat before seeing it.
Build a hierarchy
Choose a foreground cue, a local environmental layer, and a distant bed for a representative moment. Listen with each isolated. If everything competes, reduce masking through timing, frequency balance, or selective ducking. Keep dialogue and gameplay warnings intelligible during the busiest sequence. Compare alternatives at matched loudness so volume alone does not decide the result.
- World feels empty. Place identifiable sounds near plausible sources. Tie birds, machinery, or footsteps to time, movement, and world state. Match visible foliage motion to the same wind signal used for ambience. Leave quiet intervals so details remain distinct.
- Repetition breaks immersion. Check whether the same event fires twice through animation and simulation. Use surface-aware variants, recent-history exclusion, and modest pitch or gain variation. Keep important signals recognizable. Check loop seams across multiple cycles.
- Rooms sound identical. Walk through a doorway while listening to a fixed emitter. Inspect listener position, attenuation scale, occlusion, and reverb transitions. Blend room effects across boundaries. Avoid abrupt toggling when the player stands on a threshold.
- Action feels disconnected. Compare event timing with actual playback onset. Preload short timing-critical cues when memory permits. Stream long beds where supported. Avoid allocating new playback objects every frame. Limit concurrent voices and prioritize critical feedback.
Respect the playback environment
For browser games, initialize or resume audio after a supported user gesture. Handle muted starts, suspended contexts, focus changes, and scene reloads. Ensure background loops are released when leaving a level and user volume settings survive transitions. For mobile, test interruptions and return from background where possible.

Check headphones, mono output, and a small speaker when available. Test with sound disabled. Critical information should remain available through visual, caption, or haptic cues appropriate to the platform. Verify separate volume controls and peak headroom during overlapping events. If playback cannot be heard in the current environment, distinguish event timing and asset loading checks from a listening review.
Decision example
If a cave feels lifeless, pause the music and cross the entrance slowly. When footsteps stay bright and dry throughout, try blending in short room reflections at the threshold. Check that the effect recedes on exit and speech remains clear.


