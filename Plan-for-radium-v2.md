# Goals for Radium Engine v2

## Infrastructure
* moving to gitlab + code reviews
* unit tests 
* weekly CI scripts (just cron jobs first + visual tests with a few scenes)

## Core
* Math primtive files renaming
* efficient geometry primitives (e.g intersection, raycast, etc.)
* finish grids (#37) and remove old stuff
* Asynchronous Tasks(#24)
* Templated acceleration structures (DBVH, Kd-tree, ...)

## Engine 
* Refactor of object system with proper ownership (#35) and RAII
* Better communication interface across systems/components (#28 and #29)
* Proper shaders for wireframe / flat etc 
* Better sharing of render parameters (e.g materials)
* CUDA Interop
* Proper asset management

## Plugins
* True dynamic plugins
* Qt free plugins system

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