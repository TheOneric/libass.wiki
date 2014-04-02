ASS v5.0 is a concept currently in the planning phase within the libass dev team. It would be triggered by a version header, and would change parsing to allow new tags to be used, and old VSFilter-emulation quirks to be skipped.

Planned features
================
* Completely spec out everything *before* implementation
* Gradients: http://privatepaste.com/999966f538
* Remove all VSFilter-compat hacks
* Four-point text distortion
* Vertical spacing tag (\fspy)
* Escape character using backslashes (e.g. `\\N`, `\{`)