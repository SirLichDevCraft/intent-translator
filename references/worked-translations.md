# Worked translations

These hypothetical cases illustrate how evidence changes the technical request. Use the current project's evidence in their place.
“Make checkout feel instant”
Outcome — A buyer sees immediate feedback and can safely recover from a slow connection.

Evidence — Suppose the browser sends two order requests after a double tap and a response can time out after commit.

Technical request — Show a pending state immediately. Reuse a stable key for retries of the same purchase. Enforce uniqueness per buyer and operation on the server, reject conflicting payloads, and reconcile payment status before confirming success. Keep a new purchase distinct.

Acceptance — In a payment sandbox, double tap and drop the first response after commit. Retry and verify one order, one charge, and an accurate receipt. Check a declined payment remains recoverable.
“Make the dashboard look premium”
Outcome — A manager can spot the main metric and next action at a glance.

Evidence — If all tiles compete equally, inspect visual weight and grouping at both phone and desktop widths.

Technical request — Group secondary metrics, give the primary number stronger type contrast, and align spacing to existing tokens. Preserve the brand palette.

Acceptance — Compare screenshots with identical data and long labels. Check reading order, keyboard focus, contrast, and overflow at zoom.
“Make the API scale”
Outcome — Keep the list endpoint responsive as concurrent usage grows.

Evidence — Measure latency percentiles, errors, and query counts with representative data. If each row triggers a query, isolate that cost before considering caching.

Technical request — Batch related reads within the authorized tenant and preserve pagination and ordering.

Acceptance — Repeat the same load profile. Compare p95 latency and error rate, check query count no longer grows per row, and test tenant isolation.
“Make desktop saving rock solid”
Outcome — An interrupted save leaves a readable document.

Evidence — If the writer truncates the original before serialization completes, reproduce interruption on a disposable copy.

Technical request — Write and validate a temporary sibling file, flush as required by the platform, then use supported atomic replacement. Preserve permissions and surface failures without clearing the dirty flag.

Acceptance — Inject disk-full and interrupted-write failures. Reopen the prior document, retry, and confirm a successful round trip with an older file.
“Make this CLI easier to maintain”
Outcome — Adding an output format should require editing one formatter.

Evidence — If formatting and parsing are interleaved, capture existing text, JSON, error streams, and exit codes.

Technical request — Separate result construction from formatting behind a small function boundary. Keep existing flags and defaults.

Acceptance — Compare successful and invalid invocations against the captured behavior, including piped output.
“Make this forest more realistic”
Outcome — Trees feel rooted in the terrain while keeping the stylized palette.

Evidence — Check mesh placement before lighting. If roots already touch the slope but shadows appear detached, inspect shadow bias.

Technical request — Correct placement where needed. Tune bias for the active light and camera range. Consider baked indirect lighting only if missing bounce light remains visible on static scenery.

Acceptance — Compare fixed views on slopes and flat ground. Check contact, shadow artifacts in motion, and frame time on target hardware.
“Make combat hit harder”
Outcome — Successful hits feel distinct without slowing controls.

Evidence — If hit confirmation is timely but impact cues lag, inspect animation events and audio timing.

Technical request — Synchronize sound and target reaction to confirmed contact. Preserve damage, input buffering, and simulation timing. Respect reduced-motion options.

Acceptance — Replay hits, misses, and rapid combos at different frame rates. Verify cue timing, unchanged damage, and responsive follow-up inputs.
“Make driving feel heavier but keep it arcade”
Outcome — The car should visibly settle into turns while steering still responds on the first input.

Evidence — Replay a slalom. If the wheels turn promptly and the path feels right but the chassis stays rigid, the missing cue is visual.

Technical request — Drive a bounded visual body roll from lateral acceleration and damp the return to neutral. Keep the collision body, tire model, steering curve, and horizon stable.

Acceptance — Compare identical inputs at two frame rates. Check the path and stopping distance stay consistent, the chassis settles after reversing direction, and no wheel clips through the body.
“Make offline sync trustworthy”
Outcome — Users can tell which edits are local and recover conflicting work.

Evidence — If reopening offline loses pending edits, inspect durable storage before tuning retries.

Technical request — Persist each local edit and its pending operation together. Retain a stable operation ID across retries, compare the base revision on the server, and preserve both versions on conflict. Show pending, synced, and conflict states.

Acceptance — Edit offline, restart, edit elsewhere, reconnect twice. Verify both versions remain available, retries do not duplicate changes, and a rejected update never appears synced.

