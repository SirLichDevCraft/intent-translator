# Frontend design

Start with the action a person should recognize first. Capture a representative screen with real content lengths. Trace how the eye moves from page title through evidence to the next action. Identify the first point of hesitation before changing the visual system.
Translate aesthetic feedback
- Premium or polished. Inspect the page at thumbnail size. If everything shouts, reduce competing headings, borders, saturated fills, and repeated calls to action. Give one focal element room. At full size, align text baselines, reconcile icon weight with type, and check numeral alignment. Retain recognizable brand details.
- Too generic. Find a feature of the actual product worth showing. A route planner might lead with an editable route preview. A reporting tool might lead with the change since last week. Replace decorative repetition with meaningful content. Respect the existing design system when extending a product.
- Too busy. Separate information needed for the immediate decision from details used occasionally. Group related controls by proximity. Keep comparisons aligned and critical warnings visible. Dense tables may benefit from quieter rules and consistent columns more than extra whitespace.
- Feels sluggish. Observe pointer down, local response, network completion, and painted result separately. Give immediate feedback while a write is pending. Preserve entered values and a recovery path when it fails. Avoid animating every transition.
Choose the implementation
Use existing tokens and shared components when the change should apply everywhere. If only a checkout summary needs different spacing, scope it locally. Test content-driven breakpoints by resizing until the design breaks. Decide which elements wrap, stack, or scroll intentionally. Avoid duplicating interactive controls for mobile and desktop when layout alone can solve it.

For motion, define what changed and where attention should move. A short transition can explain that an item moved into a list. If the transition delays input or obscures focus, simplify it. Offer reduced motion and preserve the final state.
Review the result
Compare the same content at narrow, intermediate, and wide widths. Include a long unbroken value, an empty list, slow loading, and a recoverable error when relevant. Navigate without a mouse. Check focus visibility, accessible names, dialog focus return, contrast, zoom, and touch targets. Confirm screen reader reading order follows the task. A screenshot can show clipping but cannot establish keyboard usability. Report which interactions were exercised.
Decision example
If a settings page feels cluttered, try grouping options around user tasks. Check whether someone can find the most common setting without opening several sections. Keep the current value visible when collapsing optional controls.


