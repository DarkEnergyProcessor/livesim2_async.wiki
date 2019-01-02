This page will lists all problems known in Live Simulator: 2, ordered by their date of reported.

Video Bg. error with "Invalid Operation"
----------------------------------------
Version: v3.0.0-beta1  
Fixed In: v3.0.3

Some graphics drivers doesn't support the usage of R8 single-channel texture (shakes fist at Adreno 5xx and later GPUs). LOVE just check if it's either GL3 or GLES3 and assume R8 available, which is not the case. This is not a problem in Live Simulator: 2 itself.
