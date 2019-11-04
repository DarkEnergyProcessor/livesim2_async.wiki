This page will lists all problems known in Live Simulator: 2, ordered by their date of reported.

Video Bg. error with "Invalid Operation"
-----
Version: v3.0.0-beta1  
Fixed In: v3.0.3

Some graphics drivers doesn't support the usage of R8 single-channel texture (shakes fist at Adreno 5xx and later GPUs). LOVE just check if it's either GL3 or GLES3 and assume R8 available, which is not the case. This is not a problem in Live Simulator: 2 itself.

Performance Problems in Some GPUs When Using LOVE 11.2 and Earlier
-----
Version: v2.0.0  
Fixed In: v4.0.0-beta3/v3.0.7?

See love2d/love@1896f82. Live Simulator: 2 workaround this by backporting LOVE 11.3 shader stage code and inject it to LOVE code.
