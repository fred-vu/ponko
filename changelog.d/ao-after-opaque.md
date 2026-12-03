<!-- area: Rendering -->
### Added
- `Post::ao_after_opaque`: ambient occlusion traced after the opaque pass
  and multiplied over its picture (as URP's "After Opaque"), so it no
  longer forces a depth prepass of every solid surface.
