# Module 5 — Cross-Conformal

Module 5 improves the reliability of the calibration threshold used elsewhere in the system when the available labeled calibration data is small. Standard split-conformal calibration (a single fixed split of the calibration set) can saturate at its maximum threshold value when too few labeled examples are available, making the system unable to fine-tune itself. Module 5 replaces this single split with a k-fold rotation, reusing the same data more efficiently to produce a stable, non-saturated threshold.

This module does not perform scoring (Module 1) or flagging (Module 2) — it only produces the calibrated threshold value that those modules consume.