# Extensions

---
**This page still needs to be reviewed**, content subject to potentially major corrections and/or additions  
---

Libass supports some libass-specific extension to ASS. Generally speaking you should be aware, that using any of them will lead to incompatibilities with other renderers and for portability reasons you should avoid extensions unless they bring a significant benefit you are unable to achieve by standard means.  
In some cases, *VSFilter will still be able to correctly display most of your file, with only minor annoyances and you might be able to get away with using a libass extension. But you should always carefully consider if you actually *need* the extension and be aware that your script is no longer portable when using it.  
In – hopefully rare – cases these incompatibilities can also go the other way around, when a *VSFilter-tailored script accidentally triggers a libass extension.  
*If you want to write portable scripts, you may also want to take a look at <a href="">Libass-VSFilter differences</a> (not yet written)*

**Here's the short overwiew of extensions:**

[//]: # (manually kept up to date, because Markdown isn't as cool as LaTeX)
1. [Literal Curly Brackets](#literal-curly-brackets)
2. [Kerning](#kerning)
3. [Ligatures](#ligatures)
4. [BorderStyle=4](#borderstyle4)
5. [Custom Format Lines](#custom-format-lines)

---

We will categorise the detriment of an extension, when script is not displayed with libass into:
<dl>
 <dt>soft-break:</dt>
  <dd>Typesets may be off, text may not look as nice, but the general text content/meaning should still get across. Albeit be it with potentially some annoyances for the reader.</dd>
 <dt>hard-break:</dt>
  <dd>Significant text portions go missing.</dd>
</dl>

## Literal Curly Brackets
_generally **[soft-break]**, but **[hard-break]** possible if care is not taken:_  

In regular ASS it is simply not possible to output a literal opening curly bracket(cb) `{`, and your ability to output a closing cb `}` depends on context.
In libass you can produce literal cbs by escaping them with backslashes.  
Eg `Did you know\{: some people can't see this text\} ?` will render like this:
<dl>
 <dt>libass:</dt>
   <dd>Did you know{: Some people can't see this text} ?</dd>
 <dt>*VSFilter:</dt>
   <dd>Did you know ?</dd>
</dl>
This also illustrates the problem with using this: If care is not taken you'll create an command block and hide some – potentially crucial – text. *(Command blocks are often abused as inline comments)*

[**TODO:** Test the following paragraph to make sure I'm not writing some nonsense here.]  
To avoid this, provide an closing cb in form of an empty command block to *VSFilter after all escaped opening cbs, like this `\{{}Hi`.  
As for closing cb: If you take care you don't need to escape them in either *VSFilter or libass, as without a matching opening cb they are not treated special. An unmatched closing cb will just render as an literal c `}`.
Let's take a look at the following example:
```\{{}Hi} \{{}Hi!\}```
This is still not be portable (as expected), but much less worse than before:
<dl>
 <dt>libass:</dt>
   <dd>{Hi} {Hi!}</dd>
 <dt>*VSFilter:</dt>
   <dd>\Hi} \Hi\}</dd>
</dl>

## Kerning
_**[soft-break]**:_  

With libass you can use the special header `Kerning: yes` in `[Script Info]` to enable text kerning.
*VSFilter will simply ignore this and not kern your text. If your file contains pixel typesets some things may break with/without kerning.  
In abscence of typesets this, this should probably be the safest extension to use.

## Ligatures
_**[soft-break]**:_  

Libass (Currently) supports automatic <a href="">ligatures</a>, unlike *VSFilter. Ligatures can be useful for eg handwriting-fonts or any more complex font.  **Caution:** When rendered with *VSFilter no ligatures will be displayed, this may lessen the intended effect or just look very strange. The text content will still carry across though.  
Problems may arise the other way around, when broken fonts are being used. If the font has invalid or nonsensical ligatures the text may display ""fine"" in VSFilter but mangled in libass. See eg <a href="https://github.com/libass/libass/issues/228">here</a> for an example.

> **NOTE:** <a href="https://github.com/libass/libass/issues/136">It is being discussed</a> if this behaviour should be able to be toggled off with, or even guarded behind a `[Script Info]` header like with Kerning (requiring explicit enabling). If you are relying on this now, your script may soft-break in future libass versions should this header be opt-in instead of opt-out.


## BorderStyle=4
_**[soft-break]**: (¿¿probably??, not sure what VSFilter does)_  

**TODO:** I'm actually not entirely sure what that does to be sufficiently different from BorderStyle=3. Also I wonder if there ever was an BorderStyle=2 in SSA.

## Custom format lines
_**very very [hard break]**_  

*VSFilter doesn't parse the `[Style]` and `[Events]` format lines and always assumes the following layout:
```
[V4+ Styles]
Format: Name, Fontname, Fontsize, PrimaryColour, SecondaryColour, OutlineColour, BackColour, Bold, Italic, Underline, Strikeout, ScaleX, ScaleY, Spacing, Angle, BorderStyle, Outline, Shadow, Alignment, MarginL, MarginR, MarginV, Encoding
...

[Events]
Format: Layer, Start, End, Style, Name, MarginL, MarginR, MarginV, Effect, Text
```
Libass allows to shuffle or shorten the format lines like this. Note that `Text` must **always** be the last column and that if the `Style` column in the Event field is missing you will always get the default ASS-Style, **not your Default style !**
(RFC: Is this intended or a bug ?)
```
[V4+ Styles]
Format: Name, Fontname, Fontsize, PrimaryColour, SecondaryColour, OutlineColour, BackColour, Bold, Italic, Underline, BorderStyle, Outline, Shadow, Alignment, MarginL, MarginR, MarginV
...

[Events]
Format: Start, End, Style, Text
```
As using this libass extension renders all other Renderers unable to do *anything* with your file, the use of it is **especially discouraged**. Also you are always able to just fill in the ""unneeded"" columns and sort them in standard order without limiting your options.  
<sup>Please don't use this.</sup>

> **NOTE:** Using custom format lines will also change the default fallback value of `ScaledBorderAndShadow` to `yes` instead of the regular `no` for backwards compatibility reasons.