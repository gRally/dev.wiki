# render.ini
This is the graphics configuration file:

## [graph_detail]
 * `anisotropy = ` texture anisotropy
 * `sky_dist = ` the real far distance to place the skydome (meters).
 * `view_dist = ` the culling distance
 * `quality_level = ` the level of the quality *(-1: manual: see below; 1: low)*

## [quality]
 * `billboardsFaceCameraPosition =  ` true
 * `blendWeights =  ` onebone|twobones|fourbones
 * `lodBias =  ` 2.0
 * `masterTextureLimit =  ` 0
 * `maximumLODLevel =  ` 0
 * `maxQueuedFrames =  ` 1
 * `particleRaycastBudget =  ` 4096
 * `pixelLightCount =  ` 4
 * `realtimeReflectionProbes =  ` true
 * `shadowCascade2Split =  ` 0.33333
 * `shadowCascade4Split =  ` 0.1, 0.2, 0.5
 * `shadowCascades =  ` 4
 * `shadowDistance =  ` 100
 * `shadowProjection =  ` closefit|stablefit
 * `softVegetation =  ` true

## [graph_reflect]
 * `enable = ` true
 * `shadow_distance = ` 40
 * `resolution = ` 512
 * `slicing_mode = ` allfacesatonce|individualfaces

## [monitor]
 * `vr = ` enable or disable virtual reality
 * `trimonitor = ` enable or disable trimonitor management
 * `separate_renders = ` if trimonitor is enabled, enable the separate render
 * `distance = ` if trimonitor and separate renders, the distance from the central monitor
 * `width = ` if trimonitor and separate renders, the monitor width
 * `bezel = ` if trimonitor and separate renders, the monitor bezel
 * `angle = ` if trimonitor and separate renders, the angle between the central and the lateral monitor
 * `fov = ` the fov of the monitor (single or trimonitor with single render)

## [video]
 * `fsaa = ` 0
 * `fullscreen = ` false
 * `hdr = ` false
 * `bloom =  ` false
 * `tonemapping =  ` false
 * `vsync = ` false
 * `windowx = ` 960
 * `windowy = ` 540
