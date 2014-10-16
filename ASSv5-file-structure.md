(Assumes familiarity with old ASS.)

# Text format
All ASSv5 files are UTF-8 text, with no BOM. All lines in ASSv5 end with U+000A LINE FEED; U+000D is invalid and may cause unexpected behavior.

# Header

Unlike old ASS, text shaping works as "expected", and the VSFilter hacks wrt. override tags are not applied. Each file must start with the following line:

```
[Script Info v5]
```

(The version in the header line is new. Rationale: we're not compatible to old ASS anyway, and we don't want to force parsers to use the same code for old ASS and ASSv5, since the differences are too big anyway. libass doesn't even parse the ``ScriptType`` header.)

After that, any line starting with ``#`` (and no whitespace before that) is treated as comment and not parsed. Unlike old ASS, we use ``#`` instead of ``;``, because ASSv5 is hip and modern.

# Fields

The rest of the file consists of fields in the form of ``FieldName: value``. Defined fields are listed as follows. The ``value`` is field specific. Often, it will be a comma separated list of parameters.

Sections are abolished. Styles and events are special fields.

Some global ordering is imposed on the fields: after the first ``Event`` field, no other fields are allowed. This solves forward-reference issues, and ensures that Matroska muxing/demuxing doesn't change the file contents.

## ScriptResX/Y

ScriptResX and ScriptResY work similar as PlayResX/Y in old ASS:

```
ScriptResX: 1280
ScriptResY: 720
```

This defines the virtual script resolution, used for absolute positioning. The virtual canvas is basically expanded to the video display size. Unlike as in old ASS and VSFilter, mismatching video and script aspect does not lead to the script being stretched. Instead, the script canvas is letter-boxed. For anamorphic video, the display size is considered, and the video storage size has no influence on anything.

## Style

There can be multiple style fields:

```
Style: default, \fn(Adobe Bloated Slow Sans)
```

The first field is the style name. It can contain any characters with code points ``>= 32``, and excluding the characters ``,``, ``(``, ``)``.

The second and last field contains 0 or more style override tags (defined later). Not all tags are allowed in styles (e.g. ``\pos`` is not, because it makes no sense). The tag documentation documents for each tag whether it can appear in a style.

Each style field defines a new style. Duplicate names are not allowed. If they happen anyway, later styles with the same name must be ignored, and the library may output a warning. Note that there is no explicit style section or ``Format:`` header.

## Events

Each ``Event`` field defines a timed text event:

```
Event: 00:00:01.000,00:00:02.000,dialogue,{\style(some style)}Hello world!
```

The 1st and 2nd fields contain the timestamp in ``hh:mm:ss.mmm`` format. This is similar to old ASS, but with milliseconds precision, and two digits for hours.

Note: for further discussion of the ASSv5 spec, it should be made clear that no event shall influence another non-overlapping event. (With the possible exception of dialogue collision handling.)

The 3rd field describes the event type:
* ``dialogue``: normal dialogue text
* ``sign``: typesetting (TODO: explain the significance of this)

(Rationale: this avoids 1. having an extra section for events (like ASSv4), and 2. the muxer only has to know and understand the ``Event:`` field when packetizing the file. This is simpler than the alternatives.)

(TODO: how to treat unknown event types?)

The 4th and last field contains the event text. The event text is displayed as it exists in the file, with the following additional processing:
* Text between ``{`` and ``}`` is specially interpreted. Like with old ASS, all text inside of it is interpreted as comment, except that ``\`` starts override tags.
* Outside of ``{`` and ``}``, only ``\\N`` and ``\{`` are interpreted. (TODO: really?)

Like with styles, there is no separate event section.

# Override tags

Tags can appear in ``Style:`` fields (2nd field) and ``Event:`` fields (4th field, inside of ``{`` and ``}`` regions). They always start with ``\``, and are followed by a tag identifier (which consists of ASCII ``a-z`` only). Tags taking multiple parameters, or a single string parameter, are followed by a parameter list opened with ``(`` and closed with ``)``. Tags taking a single boolean or numeric argument may optionally drop the parens.

Some tags can be nested.

All tags other than ``\style`` have default values, which are used if no value is specified in the event or in any style it includes.

## Option types
### Booleans
Boolean arguments may be either ``+`` (true) or ``-`` (false).
### Integers
Integers are expressed as base 10. Leading zeroes are ignored.
### Floating Point
Floating point values are expressed as base 10, and may use E-notation.

## Positioning

```
\pos()
\pos(x, y)
```

In the first form, this tag disables positioning. This is the default. (FIXME: Explain what this means)
In the second form, ``x`` and ``y`` are floating-point numbers representing the line's position on-screen.

## Italics

```
\i(mode)
```

``mode`` is a boolean enabling or disabling italics. It defaults to false.

## Styles

```
\style(name)
```

Apply a style previously defined with ``Style:``. This tag acts as if the content of the specified style had been included directly instead of the ``\style`` tag. 

This tag can appear in styles. When used in styles, it can only reference styles that have already been defined.

## Other tags

TODO: this should document all tags. In particular, if you have a random idea, start by specifying the damn tag, with all its corner cases and all questions answered.

# Matroska mapping

The codec ID is ``S_TEXT/BUTTMADINSANE``. Muxers converting ASSv5 files to subtitle tracks shall copy the first line and all fields except ``Event`` into the CodecPrivate element. Each ``Event`` field must be parsed and processed in the following way:

1. Drop the ``Event: `` prefix.
2. Parse and drop the timestamps; they are transferred as Matroska timecode and block duration.
3. Prefix the zero-indexed event number (the first event in the file has number 0, the second is 1, etc.)
4. Write as Matroska packet

For example, this:
```
Event: 00:00:01.000,00:00:02.000,dialogue,{\style(some style)}Hello world!
```
Becomes:
```
123,dialogue,{\style(some style)}Hello world!
```
(Assuming this is the 123th event.)

This is somewhat similar to old ASS. Unlike old ASS, ``Event`` is the only kind of line that can be timed and can appear in packets.