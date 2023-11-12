===================
SSA Version History
===================

This page tries to gather information about older SSA subtitle format
versions as a historic note. Versions before v4 are not supported by libass
and not supported properly in VSFilter either.
For authoring new subs, don’t use legacy SSA versions; use ASS (v4+).

It is based on archived information from the original Sub Station Alpha editor by Kotus
*(see last section for details and links to the most relevant resources)*.
So far no testing could be done with installations of Sub Station Alpha itself.

This pretends there are no errors in the documentation and the
sample files are all valid and what they claim to be, unless
this information already contains contradictions itself.

Basic familiarity with ASS or VSFilter-flavoured SSAv4 is assumed;
this focuses on the differences from the latter.

Version Timeline
================

The limited resolution of archived snapshots and the news entries on the website
being truncated means there’s some uncertainty wrt to the exact release dates.

:v1:
  ≤ 1996 *(v1.03 was released on 1996.11.23; the copyright date in v5 preview suggest the first release was within 1996)*
:v2:
  early 1997 *(v2.02 was released in between 1997.02.03 and 1996.06.09)*
:v2.99:
  1997.08.03, served as an in between which already had some but not yet all of v3’s features
  The only archived information about it seems to be the v2.99 news page.
  No attempt was made to reconstruct its file layout.
:v3:
  late 1997 *(likely around 1997.09.21 which Kotus was previously targeting)*
:v4:
  | early 1999? *(at 1998.12.02 v4.00 wasn't released yet, at 1999.01.17 it already was)*
  | The last proper release of SSA was v4.08 on 2000.06.25.
:v5 Beta:
  released together with v4.08 in 2000.
  After that no new updates were posted on the website afaict before it went offline around 2003.

Initially Sub Station Alpha needed a registration key, but by February 1997 a
valid key was published next to the download and with v2 it became regular freeware [#SSAFreeware]_.


General File Structure and Notes
================================

Sections and ``Format:`` lines were only introduced in v4 [#FormatLines]_.
Before this, the available files written by Sub Station Alpha
still put all headers, styles and events into the typical order,
but without any empty lines in between or sections.

The ``ScriptType`` header only appears starts to appears in files with v3.
However, (except for one early(?) v1 file) there are in-file
comments indicating the version.
In some v3 and v4 files there is a leading ``Comment:`` line using v1’s
event format informing any readers about the version of this file and that
a newer SSA program is needed.

| Besides ``Comment:`` events which show up in editors, any line prefixed with ``!:``
  was an in-file comment not visible from editors.
  Sub Station Alpha used this to document files being created by it and with which major version.
| In modern editors and parsers ``!:`` is neither explicitly ignored nor ever written.
  Beginning with VSFilter, the convention for comments denoting the generating program is to use a ``;`` prefix.



Embedded Files
==============

Support for embedded font and picture files was added only in v4 [#EmbeddedFiles]_.

Event Format
============

Since actual ``Format:`` lines were only introduced in v4,
pseudo format lines shown for earlier versions merely serve as
a compact description of what the fields were used for.
They would **not** show up in files.

v2 - v4
-------
::

  Format: Marked, Start, End, Style, Name, MarginL, MarginR, MarginV, Effect, Text

- v2 added the ``Effect`` field
- v2.99 introduced midtitle and toptitle event alignment values.

v1
--
::

  Format: Marked, Start, End, Style, Name, MarginL, MarginR, MarginV, Text


Style Format
============

Since actual ``Format:`` lines were only introduced in v4,
pseudo format lines shown for earlier versions merely serve as
a compact description of what the fields were used for.
They would **not** show up in files.

Unlike in VSFilter-flavoured SSAv4 and ASS, Shadow and Outline values are limited to at most 4px
(and just like in guliverkli1 only integers).

v4
--
::

  Format: Name, Fontname, Fontsize, PrimaryColour, SecondaryColour, TertiaryColour, BackColour, Bold, Italic, BorderStyle, Outline, Shadow, Alignment, MarginL, MarginR, MarginV, AlphaLevel, Encoding

v4 added ``Encoding``, made ``AlphaLevel`` do something and
split Shadow and Outline making it possible to have both simultaneously.

According to v4’s progress report and docs a non-zero shadow will enforce a 1px outline.

v3
--
::

  Format: Name, Fontname, Fontsize, PrimaryColour, SecondaryColour, TertiaryColour, ShadowColour, Bold, Italic, FontEffect, Shadow, Alignment, MarginL, MarginR, MarginV, AlphaLevel

v3 added the ``Alignment`` values for mid- and toptitles.
And while the ``AlphaLevel`` field already exists, it is documented to
be *ignored* and different available sample files write both ``0`` and ``255`` into
this position indicating that one really should just discard it [#v3UnfinishedFeatures]_.

Furthermore, instead of ``BorderStyle`` the docs call this field ``FontEffect``, and ``BackColour`` is called ``ShadowColour`` (reminder: ``Outline`` and ``Shadow`` aren't split yet).
How exactly this worked is a bit tricky since the v3 format doc, v3 user guide,
Kotus’ news announcements and sample files disagree with each other.

| The v3 format doc claim this were a boolean field toggling Shadow on/off
  with -1 being ``true`` (shadows) and 0 ``false`` (no shadow).
  The following field also is only documented to control shadow “width”.
  Outlines are only mentioned wrt to there being no inline override for “shaodw/outline type and depth”
  and ``ShadowColour`` controlling the “outline shadows”.
| This suggests either only shadows existed in v3 or at most that a
  fixed-width border was always created with ``FontEffect=0``

| However, news entries on v4’s progress highlight shadows and borders now being possible simultaneously.
| Furthermore, the user guide for v3 clearly indicates that the border width is controllable *(and capped to 4px)*.
| Adding onto that, the news entries for v2.99 mention adding a new Outline type akin to modern ``BorderStyle=3``.
| Finally, the sample files also strongly disagree with this field being a simple ``0/-1`` boolean
  in *all* format versions. Available v1 samples all use a positive value of ``1``, v2 samples ``0`` and ``2``
  and v3 samples ``0`` and ``1``.

My best guess is that the format doc is erroneous in this regard and

a) ``Shadow`` controls the width of both outlines and shadows
b) ``FontEffect`` is a enum-like with
    - ``0`` no effect
    - ``1`` normal outlines, no shadows
    - ``2`` shadows, no outlines
    - ``3`` boxed outlines, no shadows

This matches up with modern ``BorderStyle=1,3``
and would explain why there is no ``BorderStyle=2`` [#FontEffectReconstruction]_.


v1 - v2
-------
::

  Format: Name, Fontname, Fontsize, PrimaryColour, SecondaryColour, TertiaryColour, ShadowColour, Bold, Italic, FontEffect, Shadow, Alignment, MarginL, MarginR, MarginV

The same note wrt ``FontEffect`` as in v3 applies here, just that the
“OpaqueBox” style *(ASS: BorderStyle=3)* definitely did not yet exists.

Event Effects
=============

Support for event effects was added in v2 (since before there was no field for it).

Information on what was supported in v2 is missing.
Judging from the available files, v2 put ``!Effect`` into the Effect field of events without one.
Later versions just use an empty string for this.

In v3 ``Karaoke`` and ``Scroll up`` were supported.

v4 added ``Banner``.

Event Types
===========

Information on v1 and v2 is missing.

Both v3 and v4 support the same set of event types:

- Dialogue
- Comment [#CommentEvent]_
- Picture
- Movie
- Sound
- Command


Override Tags
=============

v4
--
Added: ``\r``, ``\fe``, ``\N``

Prior to the addition of ``\N``, ``\n`` was the only and also always a hard line break.

v3
--
Supported all of: ``\k``, ``\a``, ``\c``, ``\fs``, ``\fn``, ``\i``, ``\b``, ``\n``

Note, no variants of ``\c`` for the individual colours existed, only plain ``\c``.

Pre v3
------
Prior to v2.99 *all* override tags always applied to the whole event.

Due to missing documentation we don't know what exactly was supported, but in our
(very small selection of) sample files the earliest version containing each of v3’s tags were:

- ``\k``:   -
- ``\a``:   v2
- ``\c``:   v2
- ``\fs``:  v2
- ``\fn``:  v2
- ``\i``:   -
- ``\b``:   -
- ``\n``:   v1

Further Remarks and Observations
================================

- Version 3.02 (1997.12.24) added JS2SSA.EXE by Elfreya to convert JACOsub files to SSA
  while retaining colour information etc *(in the previous internal import they were discarded)*
- Sub Station Alpha could import at least the following other formats:
   - JACOsub, 
   - SubSonic
   - ZeroG
   - Macsub
   - ``*.odd``
   - ``*.tts``
- ``PlayDepth`` and ``Timer`` ≠ ``100.0000`` are used even in some of the available files
- The descriptions make it clear that ``Collision: Reverse`` was meant to precalculate
  the positions of all implicitly positioned events, such that earlier ones appear above
  later ones while still not being moved after their initial appearance. This is impossible
  to support on softsub renderers who might receive their data in streams. *(And no one supports it now)*

Notes on VSFilter
=================

VSFilter can read and write SSAv4 files, ASS (v4+) and read v4++.
However, its flavour of SSAv4 differs in several ways from genuine Sub Station Alpha v4.
For one, only Dialogue (and effectively Comment) events are implemented,
it does not parse section headers or format lines,
the shift direction of vertically middle aligned subs is reversed
and probably many deviations on edgecases.

In practice, virtually all SSAv4 files distributed as softsubs expect VSFilter-flavour SSAv4,
so this is what libass also implements (or rather aims to implement) [#SSASoftSub]_.

| Note, VSFilter will reject SSA files prior to v4, since it only accepts files
  which contain at least one section header other than `[Fonts]`, but section headers
  were only introduced in v4.
  *(This is despite it not parsing or caring about sections otherwise.)*
| It thus seems safe to assume any SSA file ≤v3 found in the wild, does indeed
  expect genuine Sub Station Alpha behaviour.


Resources consulted
===================

- `Format Doc v4 <https://web.archive.org/web/19991009021735/http://www.eswat.demon.co.uk/downloads/format.zip>`_
- `Format Doc v3 <https://web.archive.org/web/19980705041820/http://www.eswat.demon.co.uk/scrformt.rtf>`_
- `User Guide v3 <https://web.archive.org/web/19980705042259/http://www.eswat.demon.co.uk/downloads/ssa3docs.zip>`_
- `User Guide v2 <https://web.archive.org/web/19970609045630/http://www.eswat.demon.co.uk/ssa2docs.zip>`_
- `v2.99 News Page <https://web.archive.org/web/19971008184402/http://www.eswat.demon.co.uk/whatsnew.html>`_
- `v4 progress report <https://web.archive.org/web/19990219231829/http://www.eswat.demon.co.uk/v4progress.html>`_
- `v5 Preview News <https://web.archive.org/web/20030625191413/http://www.eswat.demon.co.uk/OnscreenSubs.html>`_
- Sample file IDs for v3: 2177777, 2177778, 2237051, 2237052, 2406573
- Sample file IDs for v2: 2400678, 2400680
- Sample file IDs for v1: 886358, 886364, 890545

Missing pieces
--------------

I *(Oneric)* couldn't procure format docs for v2 or any docs for v1.

The lack of tests with actual Sub Station Alpha installations is,
due to me only having the executables for a few versions
(16-bit v2.02, 32-bit v4.08 and the v5 preview) and none of
the additional DLLs which are supposedly required.
I’m also not sure from which point on (if at all) Sub Station Alpha
works without a genlock device or whether there are virtual genlocks
for Win98/95 VMs.

If you have access to more documentation, genuine Sub Station Alpha file pre-v4,
a backup of SSA’s mailing list or any other further information, it would be awesome
if you could share them.
See libass’ readme for our IRC.


------------

.. Footnote Text

.. [#SSAFreeware] A `remark <https://web.archive.org/web/19990506110036/http://www.fansubs.net/fsw/tech/faq2.htm>`_
                  on fansubs.net suggest this de-facto and later proper transition to freeware was prompted
                  by someone cracking the activation algorithm.

.. [#FormatLines] And these ``Format:`` lines were explicitly intended to be parsed
                  to allow (easier) graceful handling of newer/older format version.
                  But ofc, SSAv5 was never released and VSFilter ignores them again.

.. [#EmbeddedFiles] And according to docs they actually had a kind of explicit termination
                    since all but the last lines were required to be exactly 80 characters long.
                    In VSFilter-flavour this is more messy iinm.

.. [#v3UnfinishedFeatures] This presumably fell victim to the feature cuts
   Kotus had to make for v3 after starting an important project at the dayjob.
   See Kotus’ `news announcment <https://web.archive.org/web/19971008184236/http://www.eswat.demon.co.uk:80/substation.html>`_ from 1997.09.06.

.. [#FontEffectReconstruction] However, on the other hand it seems odd for this error to persist
                               throughout v1, v2 and v3’s manual while other descriptions got updated.
                               Also the user guide suggest just setting shadow/border width to 0 already disables
                               them completely, meaning ``FontEffect=0`` as a disable would be superfluous.

.. [#CommentEvent] Ironically libass does currently not parse ``Comment`` events at all
                   resulting in a warning about a “not understood” line being logged for each of them.

.. [#SSASoftSub] Also, some of Sub Station Alpha’s features like the Command event
                 just don't make any sense for softsubs.
