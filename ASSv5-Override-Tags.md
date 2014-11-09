# ASSv5 Override Tag Specification Proposal

#### TODO:

- Document implementation details for specific tags (e.g. blur).
- Add images corresponding to the various examples.
- Add default values for all tags (mostly 0).
- Document new tags.

## Key Differences from ASS Override Tags:

ASSv5 favors a small set of tags that can take differing sets of
arguments. This is something ASS is very inconsistent about.

For example, ASS has the tags `\bord`, `\xbord`, and `\ybord` for
manipulating the appearance of a subtitle line's outline. The ASSv5
equivalent has the same name but with two forms: `\bord(4)` and
`\bord(4,3)`. The second form specifies the x and y borders separately,
while the first specifies them to be the same value.

This style of tag has some precedence in ASS. The primary example being
`\t` which has 4 forms:

```
\t([start],[end],[accel],[tags])
\t([start],[end],[tags])
\t([accel],[tags])
\t([tags])
```

There are other tags that exhibit these properties, including (but not
necessarily limited to) `\clip`, `\iclip`, `\move`, and `\b`.

(For the sake of argument, the above `\t` example is not as good as
`\clip`, because the various forms of `\t` are more like omitting
implicit default values than changing the behavior of the tag.)

## Override Tag Syntax Overview

Override tags are wrapped inside `{}`, referred to as a tag block from
now on. Within a tag block, all text that is not an override tag is
ignored by the renderer. Tag block specifics can be found [in this
section](https://github.com/libass/libass/wiki/ASSv5-file-structure#override-tags).

In general, an ASSv5 override tag will be of the form
`\tagname(arguments...)`, where `arguments...` is a comma (ASCII 0x2C)
delimited list of arguments that define the tag's behavior.

There is one exception to this syntax rule: tags that take a single
numeric or boolean argument may have the parentheses omitted.

Arguments that take multiple values can omit certain arguments by
leaving 0 or more spaces (ASCII 0x20) in place of an argument. Commas
may not be omitted. Not all override tags accept omitted arguments.
_(TODO: is this a good decision?)_

__Examples__:

`\bord(2,3)` sets the x border to 2 and the y border to 3.

`\bord(3,)` sets the x border to 3 but leaves the y border as whatever
it was previously.

`\bord( ,1.5)` sets the y border to 1.5 but leaves the x border as
whatever it was previously.

## Argument Types

There are a number of different unique argument types available in
ASSv5.

### Boolean

Boolean arguments may be either `+` (true) or `-` (false).

__Example__:

`{\b+}This text is bold. {\b-}This text is not.`

### Integer

Integers are expressed as base 10. Leading zeroes are ignored.

__Example__:

`\an1`

### Floating Point

Floating point values are expressed as base 10, and may use E-notation.

__Example__:

`\blur0.5`

### Percent

Percent values are expressed the same way as floating point numbers, but
do not accept E-notation. They are suffixed by a `%` character. Negative
percents are allowed.

Percent tags behave similarly to the way they do in CSS: they modify the
inherited value of the attribute and modify that, rather than setting a
specific value. Unless specifically noted otherwise, all tags that take
percent values as arguments exhibit this behavior. Because percentage
modification is multiplicative, values of 0 will always be 0 no matter
what percent they are modified by.

_Nota Bene_: although override tags with percent values modify the
previous value, two tags of the same type contained in a single override
block _will_ override each other. _(TODO: this is somewhat counter to
the way `\t` works, as it can modify values set earlier in the same
override block. Should this behavior be changed to match that one?)_

__Example__:

`{\bord(5)}border of 5{\bord(1)\bord(40%)}border of 2`

As shown in the above example, the `\bord(40%)` overrides the `\bord(1)`
contained in the same override block because the last tag of a given
type in a single override block is the one that is used for that tag.

### Component

A subtitle event is composed of three components. The first component,
`f` is the fill, or inner text. The second component, `o`, is the
outline/border component. The final component, `s`, is the shadow.

Lowercase `f`, `o`, and `s` are the only values that are valid
components. Any other value (including a blank argument) will be treated
as invalid syntax (resulting in the tag being ignored).

### Color

Color values come in three flavors: `RRGGBB`, `RRGGBBAA`, and `AA`.

All three are hexidecimal byte representation with a leading `#`. Values
may be upper or lower case. _(TODO: should the different forms have
different prefixes?)_

Similar to ASS, an alpha value of `FF` is completely transparent and an
alpha value of `00` is completely opaque. _(TODO: should 00 be
transparent instead?)_

__Examples__:

`RRGGBB`: `#9999CC` - in decimal, rgb(153,153,204)

`RRGGBBAA`: `#9999CCBF` - the above, but 75% transparent

`AA`: `#40` - 25% transparent

### String

A string is an unquoted collection of characters. To disambiguate from
other types, a string must not start with `+`, `-`, `[0-9]`, or `#`.
All commas in strings must be escaped `\,` to avoid conflicts with tag
argument delimitation.

## Override Tag Defintions

There are two types of override tags: global and positional. When the
line is parsed, if it contains multiple global tags of the same type,
the last such one in the entire line will be used. Positional tags are
treated similarly within the scope a single tag block. If a positional
tag appears more than once in a tag block (or multiple consecutive tag
blocks), the last instance will be used.

Additionally, the symbols :x: and :o: are used to denote whether or not
a particular tag can be transformed with `\t`. :x: means a tag cannot be
transformed, and :o: means it can.

__Unless specifically noted, tags that accept integer/float/percent values will accept mixed versions of the arguments.__

__Example__

`{\shad(5)}Shadow of 5{\shad(2,60%)}x-shadow of 2, y-shadow of 3`

## Positional Tags

### Italic - `\i([boolean])` :x:

Set italics on or off. If a font family is not available, faux italic
will be used.

_(TODO: faux italic specification.)_

__Example__:

`{\i(+)}This is italic. {\i(-)}This is not.`

### Bold - `\b` :x:

```
\b([boolean])
```
Set bold on or off. Usually a weight of 700.

```
\b([integer])
```
Set the font to a specific weight.

If a font family is not available or the specified weight is not
available, faux bold is used.

_(TODO: faux bold specification.)_

__Example__:

`{\b(+)}This is bold. {\b(600)}This is semibold.`

### Underline - `\u([float:h])` :x:

Creates an underline originating at the font baseline `h` pixels tall.

__Example__:

`{\u(2)}This is underlined. {\u(0)}This is not.`

### Strikethrough - `\strike([float:h])` :x:

Creates a strikethrough halfway between the font baseline and cap height
`h` pixels tall.

_(TODO: should it actually be halfway between the x-height and the
baseline? That would probably end up being too low.)_

__Example__:

`{\s(5.5)}This has thick strikethrough. {\s(0)}This does not have any.`

### Outline Size - `\bord` :o:

```
\bord([float|percent])
```
Sets a specific outline size for both x and y.

```
\bord([float|percent:x],[float|percent:y])
```
Sets specific outline sizes for x and y independently. Accepts blank
arguments.

If a run has a `\bord` value of 0, all tags targeting the run's second
component will do nothing.

__Example__:

`{\bord(3)}This outline is offset by 3px horizontally and 3px vertically. {\bord(2.15,)}This outline is offset by 2.15px horizontally and 3px vertically. {\bord(1,2)}This outline is offset by 1px horizontally and 2px vertically.`

### Shadow Offset - `\shad` :o:

```
\shad([float|percent])
```
Sets a specific shadow offset for both x and y.

```
\shad([float|percent:x],[float|percent:y])
```
Sets specific shadow offsets for x and y independently. Accepts blank
arguments.

If a run has a `\shad` value of 0, all tags targeting the run's second
component will do nothing.

The shadow is offset after all other rendering is done, so these values
are unaffected by e.g. rotation. Positive x values correspond to a
leftward offset and positive y values correspond to a downward offset.

The shadow offset does not affect any other attributes of the line,
especially its rotation origin.

__Example__:

`{\shad(3)}This shadow is offset by 3px horizontally and 3px vertically. {\shad(2.15,)}This shadow is offset by 2.15px horizontally and 3px vertically. {\shad(1,2)}This shadow is offset by 1px horizontally and 2px vertically.`

### Blur - `\blur` :o:

```
\blur([float|percent])
```
Sets a gaussian blur on the composited line.

```
\blur([component],[float|percent])
```

Sets the gaussian blur of a specific component.

_(TODO: gaussian blur implementation specifics.)_

__Example__:

`{\shad(3)\blur(1)}Pretty blurry {\blur(s,2.5)}with an extra blurry shadow.`

### Font Name - `\fn([string])` :x:

[See rcombs's font proposal](https://gist.github.com/rcombs/904e423a3d343e76ed0b)

__Example__:

`{\fn(Arial)}I am in Arial. {\fn(ComicSans)}I am popular.`

### Scale - `\scale` :o:

```
\scale([float|percent])
```
Sets the scale of the line.

```
\scale([float|percent:x],[float|percent:y])
```
Sets the x and y scale of the line independently. Accepts blank
arguments.

_(TODO: implementation details. There is no font size tag as in ASS. All
fonts are rendered at a specific size e.g. 200, and then scaled as
necessary. This may actually be a terrible idea.)_

### Font Spacing - `\fsp` :o:

```
\fsp([float|percent])
```
Sets additional horizontal spacing between characters. The value
specifies the number of pixels to add between consecutive characters.
May be negative.

```
\fsp([float|percent:h],[float|percent:v])
```
The first argument sets additional horizontal spacing between
characters. The second sets additional vertical spacing between lines.
Because this is a positional tag, the vertical spacing that is actually
used for a given line is the maximum spacing value in that line.

__Example__:

`{\fsp(-10)}These letters are very close together.`

### Rotation - `\rot` :o:

```
\rot([float|percent])
```
Sets rotation around the z-axis. This is special-cased because it is the
most common, and is not a perspective rotation.

```
\rot([float|percent:z],[float|percent:y],[float|percent:x])
```

Sets rotation around the `z` (orthogonal to the screen), `y` (vertical),
`x` (horizontal) and  axes. Accepts blank arguments.

All values are given in degrees from the positive x, z, and y axes
respectively, increasing counterclockwise.

_(TODO: clarify that last sentence and perspective implementation
details.)_

__Example__:

`{\rot(45)}A 45 degree angle. {\rot(50%)}A 22.5 degree angle.`

### Shearing - `\shear([float|percent:x],[float|percent:y])` :o:

Sets the shear of a the line. Shear transforms are applied before
rotations.

Unlike ASS, changing the y shear does _not_ reset the baseline.

_(TODO: ASS shear values are normalized such that a value of 1 shears a
line by its height (x-shear) or width (y-shear), creating a 45-degree
angle along the sheared sides. This scale is very small compared to
other tags. Renormalizing so e.g. 100 maps to a 45-degree angle may be
desirable. Additionally, ASS shear is calculated relative to the top-
left of a line, regardless of its origin. I think it should at least be
affected by alignment. Also math.)_

__Example__:

`{\shear(1,)}sheared {\shear(,1)}invisible`

### Color and Alpha - `\c` :o:

```
\c([color])
```
Sets the color/alpha of all components of the event to the given
color/alpha.

```
\c([component],[color])
```

Sets the color/alpha of the specified component to given color/alpha.

Recall that the `color` type can specify just color, color+alpha, or
just alpha. In the case that the value provided specifies only color or
only alpha, the unspecified attribute is unchanged from what it was
previously. Alpha is applied only to the composited glyph so that shadow
will not bleed through the outline or center. If the old ASS behavior is
desired, it can be accomplished by layering events.

__Default values__: (an example)

|component|   color   |
|:-------:|:---------:|
|    f    |`#FFFFFF00`|
|    o    |`#00000000`|
|    s    |`#00000080`|

__Example__:

`{\c(#FF0000)}Red {\c(#80)} and translucent. {\c(#00FF00BC)} Green.`

### Insert Style - `\style([string])` :o:?

Effectively inserts the tags specified by the named style in place of
the `style` tag. Because lines do not have a default style associated
with them, a name must be supplied. Note that this does _NOT_ reset the
values of tags that aren't contained within the named style.

This tag can appear in styles. When used in styles, it can only
reference styles that have already been defined.

_(TODO: styles may contain tags that can't be transformed. Does it make
sense to allow this tag to be transformed? Same question applies to
`\reset`)_

### Reset Style - `\reset([string])` :o:?

Resets all override values to their defaults and then applies values
from the named style to those defaults.

_(TODO: consider combining `\reset` and `\style` into one tag that takes
a boolean parameter specifying whether or not to reset.)_

### Transform Tags - `\t` :x:

```
\t([integer|percent:start],[integer|percent:end],[float:accel],[effects])
\t([integer|percent:start],[integer|percent:end],[effects])
\t([float:accel],[effects])
\t([effects])
```
Specifies a transformation from time `start` to time `end`
(milliseconds, relative to the start time of the line.) If `end` is
explicitly 0, it is set to the duration of the line. In the forms that
they are omitted, `start` defaults to 0 and `end` defaults to the
duration of the line. If `start` and `end` are supplied as percent
values, they refer to percent of the line's length (the actual value
used is `math.floor(line.duration*percent)`, where line.duration is in
milliseconds).

`accel` is a floating point acceleration value that must be greater than
0. Its default value is 1 (a linear transform).

`effects` is a list of fully-qualified, transformable override tags.

All of the provided tags are transformed from their initial state (their
value immediately before the `\t`). The current (render) time, start and
end times are used to calculate a normalized progress in [0,1]. The
linear progress is then raised to the `accel` power to calculate the
actual progress.

Perhaps more intelligibly, the above in psuedocode:

```
progress = (currentTime-start)/(end-start)
progress = math.pow(progress,accel)
value = (1-progress)*initialValue + progress*finalValue
```
Note that `currentTime` is relative to the start time of the line.

Transforms are evaluated sequentially. An example follows:

`{\bord(5)\t(0,5,\bord(10))\t(1,6,\bord(0))}Example`

0ms after the start of the line, the first transform would evaluate to:

```
progress = (0-0)/(5-0) = 0
value = (1-0)*5 + 0*10 = 5
```

and the second transform would evaluate to:

```
progress = (0-1)/(6-1) = 0
value = (1-0)*5 + 0*0 = 5
```

Resulting in the line being equivalent to:

`{\bord(5)}Example`

1ms after the start of the line, the first transform would evaluate to:

```
progress = (1-0)/(5-0) = 1/5 = 0.2
value = (1-0.2)*5 + 0.2*10 = 4 + 2 = 6
```

and the second transform would evaluate to:

```
progress = (1-1)/(6-1) = 0
value = (1-0)*6 + 0*0 = 6
```

Resulting in the line being equivalent to:

`{\bord(6)}Example`

2ms after the start of the line, the first transform would evaluate to:

```
progress = (2-0)/(5-0) = 2/5 = 0.4
value = (1-0.4)*5 + 0.4*10 = 3 + 4 = 7
```

and the second transform would evaluate to:

```
progress = (2-1)/(6-1) = 1/5 = 0.2
value = (1-0.2)*7 + 0.2*0 = 5.6
```

Resulting in the line being equivalent to:

`{\bord(5.6)}Example`

And so on. If `currentTime` is greater than `end`, the transform
evaluates to `effects`.

## Global Tags

_(TODO: talk about global tags that can be transformed.)_

### Fade - `\fade` :x:

Crossfades are a common enough transition technique that it makes sense
to have a special \fade() tag.

```
\fade([integer|percent:in],[integer|percent:out])
```

Equivalent to the `\fad` tag from ASS. As with `\t`, if an argument is
provided as a percent, it is treated as the percentage of the line's
duration.

```
\fade([integer|percent:time1],[color:alpha1],[integer|percent:time2],[color:alpha2],[integer|percent:time3],...)
```

A more flexible version of the `\fade` tag from ASS, as it can contain
more intermediate alpha values. As with `\t`, if an argument is provided
as a percent, it is treated as the percentage of the line's duration.
_(TODO: is allowing a variable number of arguments a bad idea?)_

_(TODO: should this really be a global tag?)

### Position - `\pos([float:x],[float:y])` :o:

Same as ASS.

__Default values__: (key: `(l|r|t|b)m` = `(left|right|top|bottom) margin`, `(w|h)` = `(ScriptResX|ScriptResY)`)

| Alignment |     x     |     y     |
|:---------:|:---------:|:---------:|
|     1     |   `lm`    |  `h-bm`   |
|     2     |`w/2+lm-rm`|  `h-bm`   |
|     3     |  `w-rm`   |  `h-bm`   |
|     4     |   `lm`    |`h/2+tm-bm`|
|     5     |`w/2+lm-rm`|`h/2+tm-bm`|
|     6     |  `w-rm`   |`h/2+tm-bm`|
|     7     |   `lm`    |   `tm`    |
|     8     |`w/2+lm-rm`|   `tm`    |
|     9     |  `w-rm`   |   `tm`    |

_(TODO: write real specification. Consider
`\pos([float:x],[float:y],[float:z])`. Translation along the z axis may
be beneficial for perspective.)_

### Origin - `\org([float:x],[float:y])` :o:

Same as ASS.

_(TODO: write real specification. Consider
`\org([float:x],[float:y],[float:z])`. Translation along the z axis may
be beneficial for perspective.)_

### Alignment - `\a([integer])` :x:

Works like the ASS `\an` tag.

### Margin - `\margin` :x:

```
\margin([float])
\margin([float:vert],[float:horiz])
\margin([float:top],[float:horiz],[float:bottom])
\margin([float:top],[float:left],[float:bottom],[float:right])
```

Might be stolen shamelessly from CSS
