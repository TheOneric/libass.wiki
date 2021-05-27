This page records observations on the behaviour of various external font APIs.

# Terminology: OpenType font names

* “GDI family name” = name ID 1.
* “Typographic family name” = name ID 16.
* “WSS family name” = name ID 21.

# Windows

Mostly verified on Windows XP, 7 and 10. Behaviour related to font managers/dynamic fonts is hearsay.

## `CreateFontIndirect` + `SelectObject` + GDI rendering (VSFilter)

* For TrueType fonts, uses names with the same platform and encoding as the first valid Microsoft-platform cmap (if any) or MacRoman cmap (otherwise). Never uses Unicode-platform names.
* Finds a TrueType font if either its GDI family name (ID 1) or its full name (ID 4) in a language best matching the current system locale equals the sought name:
    1. Uses the first name with an exact locale match if it exists.
    2. Otherwise, uses the first name with the same major language, except for Chinese the first name that is either same-Traditional/Simplified Chinese or English.
    3. Otherwise, uses the first English name, except for Chinese the first name that is either English or another variant of Chinese.
    4. Otherwise, uses the first name.
* Finds a TrueType font if its _first_ GDI family name (ID 1) in any language (or the second if the first name is the main name per above) equals the sought name.
* Ignores all other names for TrueType fonts. In particular, does not always find a TrueType font by English name.
* Finds a CFF-outline OpenType font if any of its Microsoft-platform GDI family names (ID 1) equals the sought name. (More research needed: do cmaps matter?)
* Finds a CFF-outline OpenType font if its PostScript name equals the sought name.
* Finds a Type 1 font if its Windows name, as defined in the PFM file, equals the sought name. (More research needed on encoding. It seems to be the user’s current ANSI encoding, and merely setting [`dfCharSet`](https://www.adobe.com/content/dam/acom/en/devnet/font/pdfs/5178.PFM.pdf) does not seem to override it.)
* Finds a Type 1 font if its PostScript name, as defined in the PFM file and in the PFB file’s FontName field (which must match for the font to be installed), equals the sought name.
* Finds fonts in TrueType Collection files.
* Finds a variable font’s predefined variant by name + variant name. (More research needed.)
* Finds fonts activated on demand by various font managers.

## `EnumFontFamiliesEx` (Aegisub)

* Finds a font if its single main GDI family name (including PFM Windows name for Type 1 fonts) equals the sought name.
* Ignores other family names, full names and PostScript names.
* Finds fonts activated on demand by various font managers.

## `IDWriteGdiInterop::CreateFontFromLOGFONT`

* Finds a TrueType or CFF-outline OpenType font if any of its Microsoft-platform GDI family names (ID 1) equals the sought name. (More research needed: do cmaps matter?)
* Ignores full names and PostScript names.
* Does not find Type 1 fonts.
* Finds fonts activated on demand by font managers, but only if their paths use backslashes.

## `IDWriteFactory::GetSystemFontCollection`

* Untested: does not expose Type 1 fonts.
* Does not expose fonts activated on demand by font managers or added via `AddFontResource` by MKV demuxers.

## `IDWriteFontFamily`

* Groups fonts by their WWS family name, which is synthesized for fonts that lack them. More research needed on the synthesis algorithm:

    * Arial Narrow variants and Arial Black are grouped with Arial.
    * Hiragino Sans W3 and W7 are grouped together, although Windows 7’s font explorer shows them separately.
    * Minion Pro Caption is kept separate from Minion Pro.

  In each of these cases, the fonts’ GDI family names (ID 1) differ while their typographic family names (ID 16) are the same.

* Untested: fonts with explicit WWS family names.

# macOS

## `CTFont`

* Reads Unicode-, Macintosh- and Microsoft-platform names but prefers Macintosh-platform names.
* Makes no distinction between the various kinds of family name. Generally, fonts have the same Macintosh-platform family name (ID 1) as their Microsoft-platform typographic family (ID 16) if it is present.
* Exposes only a single English and a single localized name (based on the user’s language preferences) of each kind.
* More research needed: what exactly is the “display name”? Is it related to TrueType name ID 18?
* More research needed: which family names are read/preferred in fonts with Microsoft-platform names only?

## `CTFontCollectionCreateMatchingFontDescriptors`

* Matches Microsoft-platform names even if `CTFont` does not expose them.
* Matches a name if the font’s English name equals the sought name.
* For at least some fonts, matches a name if the font’s main-language localized name (regardless of the user’s preferences) equals the sought name. Unclear how it determines the main language.

## `CTFontCreateForString`

* Alters preferred fallback fonts based on the user’s language preferences.

# Fontconfig

* Reads all platforms’ names and makes no distinction between the platforms.
* Makes no distinction between the various kinds of family name.