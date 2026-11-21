---
'@astryxdesign/cli': patch
---

[experimental] `astryx experimental theme editor how` reads the layers of a background picture as one value: a comma after a gradient or `url()` layer that another layer or the final color follows (`linear-gradient(…) 0 0 / 24px 24px, linear-gradient(90deg, …) 0 0 / 24px 24px`) no longer splits the ask, and a comma after a plain color still starts a new one.

@josephfarina
