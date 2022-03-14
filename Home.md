
### Installing MKL

Intel Math Kernel Library (MKL), is a library of math routines optimized for science and engineering. Bloch simulator uses MKL for a matrix multiplication. You can download Intel oneAPI (collection of useful tools including MKL) from intel ([here](https://www.intel.com/content/www/us/en/developer/tools/oneapi/base-toolkit-download.html)). I chose online installer and unchecked all the tools except "_Intel OneAPI Math Kernel Library_" to save space. The program only needs following libraries: _mkl_intel_lp64, mkl_intel_thread, mkl_core,_ and _libiomp5md_.


[Compile in Windows](https://github.com/aghaeifar/bloch_simulator/wiki/Compiling-in-Windows)

[Compile in Linux](https://github.com/aghaeifar/bloch_simulator/wiki/Compiling-in-Linux)

