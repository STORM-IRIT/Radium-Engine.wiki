# Goals for Radium Engine v2

## Infrastructure
* moving to gitlab + code reviews
* unit tests 
* weekly CI scripts (just cron jobs first + visual tests with a few scenes)

## Core
* Math primtive files renaming
* efficient geometry primitives (e.g intersection, raycast, etc.) (#76)
    * Low level intersection interface : input ray, shape, output intersection, posibly more ?
    * intersection "collectors" : single raycast, all points, all positive points
    * shape aware collector (give face number, point, etc)
* finish grids (#37) and remove old stuff **Done**
* Asynchronous Tasks(#24)
* Templated acceleration structures (DBVH, Kd-tree, ...)
    * Kd-tree with real median-cut, approximated median-cut and SAH

## Engine 
* Refactor of object system with proper ownership (#35) and RAII **In progress**
* Better communication interface across systems/components (#28 and #29) **In progress**
    * The component communicator is now working.
* Proper shaders for wireframe / flat etc (#78)
* Better sharing of render parameters (e.g materials) (#35)
* CUDA Interop
* Proper asset management (in progress)
* Rendering :
    * Full offline raytracing
    * Progressive raytracing : one pass = raytracing of depth 1
        * CPU version and GPU version
    * Hybrid CPU/GPU : Raster for diffus and screen-space stuff, raytrace for reflection and fancy stuff

## Plugins
* True dynamic plugins **Done**
* Qt free plugins system ** Won't do**

## Applications
* Qt editor 
  * Profiling tools
  * ...
* "Game application" 
  * In-game UI facilities (UI, ...)
  * ...

## Merging Vortex Engine

## Documentation and code consistency
* Document all classes and enforce it (cf. code reviews)
* improve manual
* remove all asserts and make_shared