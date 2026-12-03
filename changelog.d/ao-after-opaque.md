<!-- area: Rendering -->
### Added
- `Post::ao_after_opaque`: ambient occlusion traced after the opaque pass
  and multiplied over its picture (as URP's "After Opaque"), so it no
  longer forces a depth prepass of every solid surface.
- `Post::depth_prepass` (`DepthPrepass::Auto`, `Cutouts`, `All`): which
  opaque surfaces the depth prepass draws, set per frame. `Cutouts` is
  URP's forward renderer without depth priming on every GPU; `Auto` keeps
  the previous choice (solid surfaces too, except on GPUs that draw in
  tiles).
