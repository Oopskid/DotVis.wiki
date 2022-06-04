# Raytracing

## Requirements

## Algorithm

### Overview

* Rays can be searching in arbitrary locations of space, implying heavy random access
  * This is a caching/memory problem
  * This is a thread divergence problem
  * Designing the algorithm to have the ability to reorganise workload to optimise working in groups is key!
* Physical rays encounter many ray splitting events/phenomenon
  * Including fragmentation by wavelength
  * Including reflection vs refraction
  * This is a serious constraints problem (exponential)
  * Quantum mechanical probability (heuristic) based simulation is a clear inspiration (noisy)
* Rays can be cast and queried externally
  * Not all raytracing applications are graphical (e.g. rain drops)
  * Casting can be freeform
  * Enables intermediate steps
  * Adds algorithmic flexibility
  * Enables reorganisation and an overall heuristic
* Additional information and restrictions are accounted for
  * Object and intra-object ID
  * Channel masking
  * Property searching