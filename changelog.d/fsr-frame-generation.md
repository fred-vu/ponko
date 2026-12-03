<!-- area: Rendering -->
### Added
- Frame generation on every backend with compute shaders: AMD's FSR 3.1.6
  frame generation (optical flow and frame interpolation, its shaders ported
  to WGSL, MIT; notice in `NOTICE`) is the back end of
  `Graphics::set_frame_generation` wherever MetalFX's interpolator isn't
  (`GpuFeature::FrameGeneration`). The UI is laid over the generated frame
  unchanged. `PONKO_FRAME_GENERATION=fsr` picks it on macOS too.
### Changed
- `FrameGenerationStats::shown_intervals_ms` off macOS: the intervals at
  which frame generation handed images to the swap chain.
