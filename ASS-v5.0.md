ASS v5.0 is a concept currently in the planning phase within the libass dev team. It would be triggered by a version header, and would change parsing to allow new tags to be used, and old VSFilter-emulation quirks to be skipped.

Planned features
================
* Completely spec out everything *before* implementation
* Native, fast, easy, flexible gradient support
* Remove all VSFilter-compat hacks
* Corner pinning
* Vertical spacing tag (\fspy)
* Escape character using backslashes (e.g. `\\N`, `\{`)
* Well-defined semantics for \fs and font hinting
* Well-defined semantics for colors
* No \be
* Sane \blur
* Sane layering (sane from a user's perspective; not merely easy to implement)
* Differentiate between sign typesetting and normal subtitles (beware: animated normal subtitles)
  * color matching: signs should match video, subtitles screen?
  * font hinting: probably no hinting for signs, subtitles possibly hinted?
  * rescaling: ideally, signs rendered and blended at video resolution before the video is rescaled; subtitles rendered and blended at display (or indeed any) resolution
* Clean up the karaoke tags?
* Easy text replacement syntax (no need for multiple tracks to en/disable honorifics)
* Bitmap graphics support
  * Use text as a mask over a bitmap texture
* Margins: allow a different margin for top and bottom
* Styles overhaul: Reduce to 3 fields: Style name, margins, and general override tags (e.g. `Default,15/15/15/15,\fnCommie Sans`)
