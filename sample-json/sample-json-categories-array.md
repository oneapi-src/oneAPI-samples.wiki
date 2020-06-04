# `sample.json` Categories Array

This page is a partial example of how the `"categories"` key in the
`sample.json` file is used by the sample browsers (Visual Studio, Eclipse,
Visual Studio Code and CLI) to organize and present all of the available
samples.

The categories presented here are for instruction only, and are obsolete. The
names and organization shown here do not define how samples should actually be
organized, they are here to help you understand how the `"categories"` field
defines a sample tree to be presented by the sample browsers.

To see the current organizational tree of released samples, use the
`oneapi-cli` tool on Windows, Linux or Mac:

```
oneapi-cli --ignore-os
```

You can create a project from any sample presented by the `oneapi-cli` tool
and inspect the `"categories"` key inside the `sample.json` file that can be
found in the root folder of that sample. The `oneapi-cli` tool can be found in
the `dev-utilities/latest/bin` folder in an installation of the oneAPI
product.

To determine under which categories your sample should be placed, connect with
the Samples Working Group and the UI/UX team.

## An Example of `sample.json` Category Tree Organization

> **NOTE:** a sample can belong to more than one category. [See the
  "categories" array](./sample-json-specification#categories) for more
  details).

At the time of this writing (June, 2020), all categories begin with
`"Toolkit/"` at the root, even if the categories are not toolkit names. This
is a requirement of the current Samples Browser implementations.

Multiple levels in the category tree are allowed. The '/' character is used as
a separator. You can think of the `"categories"` array as defining the
location in a directory tree of the respective sample(s).

* Get Started `"categories": ["Toolkit/Get Started"],`
  * Vector Add
  * Matrix Multiplication
  * [additional samples can be included per toolkit]
* Intel® oneAPI Base Toolkit
  * oneVPL `"categories": ["Toolkit/Base Toolkit/oneVPL"],`
    * Decode accelerator selection
    * Decode with video post-processing
    * Demux and decode
    * Memory integration
    * Simple decode
  * DPC++ Compiler
    * CPU and GPU `"categories": ["Toolkit/Base Toolkit/oneAPI DPC++ Compiler/CPU and GPU"],`
      * Gamma Correction
      * RTMStencil
      * Sepia Filter
    * CPU, GPU and FPGA `"categories": ["Toolkit/Base Toolkit/oneAPI DPC++ Compiler/CPU, GPU and FPGA"],`
      * Vector Add
    * FPGA
      * Example Designs `"categories": ["Toolkit/Base Toolkit/oneAPI DPC++ Compiler/FPGA/Example Designs"],`
        * DRR
        * QR decomposition
        * gzip compression
      * Tutorials `"categories": ["Toolkit/Base Toolkit/oneAPI DPC++ Compiler/FPGA/Tutorials"],`
        * Caching local memory to improve performance
        * Compile Flow
        * Device Link
        * Double buffering to Overlap Kernel Execution with Buffer Transfer and Host-Processing
        * FPGA register
        * Loop IVDep
        * Loop Max Concurrency
        * Loop Unroll
        * Memory Attributes
        * No accessor aliasing
        * Overlapping Kernel Execution with Buffer Transfers and Host-Processing
        * Triangular loop optimization
        * Use Library
        * Using the OpenCL Intercept Layer to Profile Designs running on the FPGA
        * pipe_array
        * pipes
  * Advisor `"categories": ["Toolkit/Base Toolkit/Advisor"],`
    * Matrix Multiplication
  * VTune `"categories": ["Toolkit/Base Toolkit/VTune Profiler"],`
    * Matrix Multiplication
  * oneTBB `"categories": ["Toolkit/Base Toolkit/oneTBB"],`
    * tbb-async-scyl
    * tbb-task-sycl
* Intel® oneAPI IoT Toolkit
  * IoT Connection Tools `"categories": ["Toolkit/IoT Toolkit/IoT Connection Tools"],`
    * Analog Input
    * Digital Input
    * Digital Output
    * Interrupt service routine (ISR)
    * On-Board LED Blink
    * Pulse Width Modulation (PWM)
    * UP Squared Built-in LEDs
  * Intel C++ Compiler `"categories": ["Toolkit/IoT Toolkit/Intel C++ Compiler"],`
    * Hello IoT World
* Intel® oneAPI HPC Toolkit `"categories": ["Toolkit/HPC Toolkit"],`
  * ISO3DFD
  * ISO3DFD-omp-offload
  * Mandelbrot
  * Matrix Multiplication
  * Particle-Diffusion
  * Nbody
* Intel® oneAPI DL Framework Developer Toolkit `"categories": ["Toolkit/DL Framework Developer Toolkit"],`
  * Sample 1
  * Sample 2
