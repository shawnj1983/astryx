---
'@astryxdesign/cli': patch
---

[experimental] `astryx experimental theme editor set`: a resting look keeps what the theme sets for a part's own states. A resting background with no `--when` leaves a hover or press background the theme set for one variant (a ghost button's hover gradient) as set. A focus outline property the theme sets (`outline-color … --state focus-visible`) is kept under a resting `outline none`, and Core's focus outline style and width still come back, so keyboard focus stays visible.

@josephfarina
