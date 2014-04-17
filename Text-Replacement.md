This feature allows authors to provide multiple versions of their subtitles within a single track, letting the user choose which format to use. Common uses include dis/enabling honorifics, localized names, puns, and in-universe terms, and TL notes.

# Standard replacement types (extensible by player config)
- Honorifics ("hr")
- General localization ("lo")
- TL notes ("nt")

# Headers
```
[Replacements]
Replacement: Honorifics,Enable or disable -kun\, -chan\, etc…,hr
```
# Event syntax
```
Could you come over here, <hr+Mr. >Nagoyama<hr--san>?
```