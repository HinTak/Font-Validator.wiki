# I want to help, where do I start?

See https://github.com/HinTak/Font-Validator/issues , https://github.com/Microsoft/Font-Validator/issues , take your pick.

See also issues I filed against SharpFont, mono, etc. For example, the week I packaged for FontVal 2.1.1, I filed 3 issues at Xamarin's
bugzilla on mono, closed one of them with 1 of my 6 pulls. i.e. You can have a go at the other two bugs I filed.

You can also help catalog differences/bugs with the legacy 1.0 backend, or look at the problem of
[running the legacy backend in stock wine](https://github.com/madewokherd/wine-mono/issues/29) .

The [win64 patch](https://github.com/HinTak/Font-Validator/blob/master/freetype-win64-2.8.patch) has also a
number of [issue 1](https://github.com/HinTak/Font-Validator/issues/27), [issue 2](https://github.com/Robmaister/SharpFont/pull/112),
[more info about issue 2](https://github.com/Robmaister/SharpFont.Dependencies/pull/5),
[discussion 1](http://lists.nongnu.org/archive/html/freetype-devel/2017-05/msg00073.html),
[discussion 2](https://github.com/Robmaister/SharpFont.Dependencies/pull/5)
, and could do with some love.

Please also see "negative contribution" below.

Lastly, you can also [donating to the effort](https://sourceforge.net/p/hp-pxl-jetready/donate/) . And you can also suggest that to
some stakeholders such as [google fonts](https://github.com/googlefonts), [google fonts](https://github.com/google/fonts) too.
Google is rich. If Google wants something, they can surely afford to pay for it.

# I want to asked you some questions.

Discussion about FreeType happens at [freetype-devel mailing list](https://lists.nongnu.org/mailman/listinfo/freetype-devel). General libre
font related developments happens at [freedesktop CREATE mailing list](https://lists.freedesktop.org/mailman/listinfo/create) .
[@davelab6](https://github.com/davelab6) and [@anthrotype](https://github.com/anthrotype) are usually CC'ed on all FontVal related matters.
In fact they started it -
[post from Cosimo Lupo](http://lists.nongnu.org/archive/html/freetype-devel/2015-06/msg00021.html) and
[post from Dave Crossland](http://lists.nongnu.org/archive/html/freetype-devel/2015-06/msg00025.html) .
[This post from Dave](http://lists.nongnu.org/archive/html/freetype-devel/2015-06/msg00029.html) explains his role in the whole thing.
I only came in two days later - [first post on FontVal from Hin-Tak](http://lists.nongnu.org/archive/html/freetype-devel/2015-06/msg00038.html) .

# You are not answering my e-mails.

Sorry, what can I say?

Please also see "negative contribution" below.

## What is a "negative contribution"?

A negative contribution is where somebody demands one-to-one explanations and the monopoly of hand-holding walk-throughs.
Time spent explaining issues to one person is time lost to the community. This is called a "negative contribution".

# The "heavily customized" FreeType backend

## Where is the patch?

The first patch, also known as "b06" afterwards, was posted to freetype-devel for review in July 2016. 
The revised version from Werner Lemberg ( 
http://lists.nongnu.org/archive/html/freetype-devel/2016-07/msg00016.html )
is used essentially unchanged, for all FontVal releases afterwards.

**Note that** b06 is unsafe to be applied to system-wide FreeType. You are welcomed to improve on it to make it safe for public consumption. Everything else depends on it. [This](http://lists.nongnu.org/archive/html/freetype-devel/2016-07/msg00012.html) was one of the earliest objections.
If you need to change it, please keep [the C# side](https://github.com/HinTak/Font-Validator/blob/master/Compat/Compat.cs),
the [python side](https://github.com/HinTak/freetype-py/tree/fontval-diag) and the
[perl side](https://github.com/HinTak/p5-Font-FreeType/tree/font-diag) in sync.

```
$ cd /tmp
$ lynx --dump http://lists.nongnu.org/archive/html/freetype-devel/2016-07/msg00016.html > patch1-b06.diff
$ git clone git://git.sv.nongnu.org/freetype/freetype2.git
...
$ cd freetype2/
$ git checkout VER-2-6-4
...
$ patch -p1 --dry-run < ../patch1-b06.diff
checking file src/truetype/ttinterp.c
Hunk #1 succeeded at 90 (offset 8 lines).
...
Hunk #37 succeeded at 7260 (offset 8 lines).
$
```

You do `CFLAGS=-DFT_DIAGNOSTICS ./configure`, and fix a missing semi-colon.
Patch b06 is equivalent to the git tag `snapshot_RELEASE_2016_07_10` and `snapshot_RELEASE_2016_07_10_empy` in the
[releases](https://github.com/HinTak/Font-Validator/releases) .

### Why the name "b06"?

The proprietary 1.0 backend from Microsoft was capable of emitting exactly 70 warnings or errors about hinting instructions in fonts.
(76 documented, 2 unused, and 4 outside the backend in the C# part of the code).

Patch 1 implements 6 of the 70. "b" for beginning/beta/build, if you want.

| Patch set     | FontVal git tags      |
| ------------- | ------------- |
| b06           | `snapshot_RELEASE_2016_07_10` and `snapshot_RELEASE_2016_07_10_empy` |
| b41           | `snapshot_RELEASE_2016_07_14` and `snapshot_RELEASE_2016_07_14_empy` |
| b54           | `FontVal-2.0.0` and `FontVal-2.0.0-py` |


"b54" is culmulatively about 1900 lines:


```
$ git diff VER-2-6-4..snapshot_RELEASE_2016_07_17_build54_round2 | wc -l
1865
```

"b54" was tagged as FontVal 2.0, as it was the last which did not involve augmenting FreeType's existing internal data structures.
"b06" and up to "b54" added two externally visible routines and one variable,
outside of FreeType standard API.

After "b54", there was a "b66" . Various "b68+x" were never posted; "b69" was discussed in freetype-devel
( [b69 discussion thread](http://lists.gnu.org/archive/html/freetype-devel/2017-06/msg00015.html) ).
"b69" depends on compiler built-ins (gcc 5+, clang 3.4+). It was the reason
why there is a FontVal 2.1.1 after 2.1 .

A year after "b54",
FontVal 2.1 is officially "b70+15", and detects 15 more warnings and errors than, and functionally supercedes,
the legacy 1.0 backend. It is about 3000 lines.

```
$ git diff VER-2-8-100-g587264cfd.. | wc -l
2941
```

Including the never-posted "b68+x", it just so happened that backends were cross-built for Mac and Windows whenever the patch set increased
by about 15k; so as of FontVal 2.1, the full patch is 92k, and consists of 6 major patches plus a few dozen smaller ones to make a total of 33.

People are welcomed to improve "b06" and make it suitable for public consumption. It is what everything else is based on.

## Why did you not try harder to upstream the patch?

People who ask this question, please also see "negative contribution" above.

Werner Lemberg of FreeType gave this [response](http://lists.nongnu.org/archive/html/freetype-devel/2017-09/msg00015.html):

```
... the target of FreeType is *not* font
validation.  For this reason some errors necessary by FontValidator
will never be reported by FreeType, which instead tries to understand
even malformed fonts as much as possible.
```

- Not all changes appropriate to font diagnostics (detailed, verbose, spend as
much time as necessary, and look at problems at some details,
tracking states and precise usage of resources)
is suitable for font rendering (fast and quiet, and skip over problems quickly,
over-allocate resources slightly, catering for implementation
differences in graphics engines, and assuming that font designers can make mistakes). Some of the changes will never be accepted.

- Not being afraid of breaking system-wide font-rendering and breaking usage of your own computer
is a significant advantage. The code has never been tested that way, and currently has a number
of fatal flaws in that area, and not suitable to be upstream'ed.

- Besides, the majority of old users are windows users.
Whereas from download statistics, the majority of users in total are Mac users. There are no known linux users (except me).

- Also until quite recently, the patch set wasn't "complete" - the number refers to what proportion of the legacy backend is
implemented. There are 70 in total. b68 to b70 itself was a 12k diff, and requires switching to a newer cross-compiler.

People are welcomed to improve "b06" and make it suitable for public consumption. Then discussion about the rest can happen.

## Requests to comment on proposed improvements on b06 go unanswered.

If it looks like it has not been tested, I will not comment.

If it breaks Font Validator without offering a fix, I will not comment.

## When will the full patch set be posted?

Short Answer: The current estimate is 2024, i.e. in five years' time.

Long Answer: There are a number of tasks/conditions needed to be completed/met before it happens. The work needed is estimated to be
about a year of full-time effort, spreading over 5 years. Three things worth noting are that:

- There is a feasibility/willingness limit to time spent on an unfunded project in any given period.
Therefore the work is spreaded over 5 years in the current unfunded manner. It cannot be shortened unfunded.

- Time spent responding to arguments/flaming is also drawn from the same feasibility/willingness-limited quota pool.
Therefore any argument/flaming attempts is likely to delay it.

- Task 3 and 6 do not require access to the backend code. Others can contribute.

See also the [Font Validator 2.2 Roadmap](https://github.com/HinTak/Font-Validator/wiki/Two-years-on,-and-2.2-Roadmap) entry.

Font Validator 2.2 is currently scheduled for at least 18 months after Font Validator 2.1 .
One of the goals is to look into the impact of, and making it safe (with a
performance loss) to use the FontVal-customized Freetype system-wise
for webbrowsing, or even your terminal. The full patch set will not be posted, if at all, before
FontVal 2.2 .

**Note:** Apple announced they will stop LD*/DYLD* overrides to stop people hacking their system binaries with custom library overrides.
The Mono people came up with a new and clever way of bundling host-native libraries to cope, without depending on these variables.
The FontVal 2.1.1 binaries (Mac OS X and Unbuntu) were built in the new way, and fully operational without a visible custom freetype hanging around. It was a very rough ride to try out the new technology, and Christian Demmer offered his help to try my Mac OS X binaries **seven** times before I did it correctly. He deserves honorary mention in the 2.1.1 release notes. I am offended that people won't even give it a try and insist that they need to build freetype themselves on Linux. They do not.

It is my two-year+ work and I will not post it, until I am happy to have it out there. Not before that.
I do not need to give a reason or a time.
 
Extracts from [this thread](https://github.com/googlefonts/fontbakery/issues/1704) - Dave Crossland:

```
Felipe wants to contribute. I want to direct people to contribute. But
if no one can see the complete current codebase, how can
they contribute to the open issues? They can't, and they won't. No one
is going to contribute to an open source project where
source code isn't available. Simple as that.
```

My response:

```
I did not see the complete original Fontval code either. Microsoft did not
release their backend code . You can tell me not to work on Fontval 3 years
ago with exact same argument. Dave, you probably
should have. If you apply the same argument 3 years ago, it would
save us all a lot of pain.
```

To put it in context, Dave Crossland was the one who lobbied the incomplete code to be released for me to work on.

Here are 6 reasons at least that the backend code will not be released:

- the backend code will not be released as long as any hostile fork exists.
Before the "Catalog as much as the differences of the reports between the Microsoft backend and FreeType-based
backend..." task below, it is simply inappropriate to fork, at all.

- the backend code will not be released until it is tested safe to function patching against Linux's system-wide FreeType.
(currently scheduled for 2019 spring/summer in the Fedora 29 time frame). It will be a private testing only, and you'll need to
first convince me to risk and sacrify my own box's stability.

- the backend code will not be released until FontVal is not my personal project. That, specifically means, that the sum total of
community code contribution to the C# part exceeds my own. The backend code is currently just over 100k with a line count of
about 3000 . So try contributing 3000 lines of C# code, before argue on that.

- Microsoft had removed the code for the rasterization module, as well as refused to send me a more up-to-date binary privately for reference,
although signs suggested that development continued for 6 more years after the last public update.
The rasterization module is based on the windows graphic kernel (win32k.sys), and understandably, there are too many security
implications. The decline to send a more up-to-date binary had always been stated as due to "concerns about
reverse-engineering". Now that the work is mostly completed, before it is posted, it must be carefully checked for any
code fragments or comments that Microsoft might be unhappy about.

- In tracing the win64 crash [issue 1](https://github.com/HinTak/Font-Validator/issues/27), which eventually led to HarfBuzz,
the patch set has mushroomed to nearly 4000 lines to 126k for debugging. Most of it must be removed.

- Catalog as much as the differences of the reports between the Microsoft backend and FreeType-based
backend ( https://github.com/HinTak/FontVal-Tests-at-10pt ), document and resolve as either bugs in old,
bugs in new, or simply differences in behavior of the rendering engines. Some of these are already
documented (in the CHM file's source). In particular, in the events of a few types of errors, the
Microsoft backend would abort, while the FreeType backend can continue somewhat further. Therefore
they would agree on the first error, but the new backend emits a free more for the
later instructions. This task is likely to take a long time, but a first pass must be made.

These are the 6 reasons at least. If I think of a 7th, etc, I'll add to the list. These conditions will not be removed.

Please also read the "negative contribution" entry in the FAQ. It was written specifically as a consequence of Felipe's behavior
in summer 2017.

### What is a hostile fork?

A fork that (1) does not contribute to upstream, (2) intentionally incompatible, (3) breaking existing usage(s), is called a hostile fork.

## What other changes went into FreeType?

Patches submitted . Note that a few of the table tests in Font Validator requires the `FT_LOAD_COMPUTE_METRICS` patch,
which first appears in FreeType 2.6.1.

```
$ git log --author=Hin-Tak --format=oneline origin/master
71e29fe1c95b3a41e4df9b46e5cda5c0042d4f3d [truetype] Match ttdebug's naming of instruction mnemonics.
39af82ebbf3b55f45300eccc7660f388efd09d0b Changelog: typo, chromium issue id is 2276 instead of 2278
603121c05024aa0b9326bd07eda007da53fcbba4 Fix `FT_UINT_TO_POINTER' macro for Windows.
5efba4c4dcc865edbc2b40134b6a1b8ae3caadae Fix tracing messages.
3a528bbe5aec292598f655567ac48a06e3d2c137 [truetype] Record the end of IDEFs.
b8398720556ae561d568361f73733978b7730db7 Stray character in ChangeLog.21.
265ade8e807819e6a3f93671df1382c56ba50f85 Add new FT_LOAD_COMPUTE_METRICS load flag.
```

Bugs reported or changes suggested:

```
$ git log --grep=Hin-Tak --format=oneline origin/master
7f82c6db84cde06dc9561c70a14823461acc6e2b Update Visual C 2010 project files.
39af82ebbf3b55f45300eccc7660f388efd09d0b Changelog: typo, chromium issue id is 2276 instead of 2278
5efda13f60d5845d5df6437f2b8d3f55898393fe [sfnt] Return proper scaling values for SBIX bitmaps.
6e5445a232cbdbf18a45629cf2f12a81c043607f [truetype] Fix error handling for embedded bitmaps.
ddf38726996d2293ea11f6f322ae5abb9049fbed [truetype] Fix commit from 2014-11-24.
86eb43a99437c455d54fccf1fa3aef2793d9ded8 * src/truetype/ttinterp.c (Ins_MIRP): Fix copy-and-paste error.
4187753970107f5892df78dad87968ab2ffb1b28 [bzip2, gzip, lzw] Harmonize function signatures with prototype.
b8398720556ae561d568361f73733978b7730db7 Stray character in ChangeLog.21.
e962a914fdee0e442c3a3da8650edf0c04f1dae4 Avoid `long long' warnings with older gcc compilers. Problem reported by Hin-Tak Leung <htl10@users.sourceforge.net>.
e2d2b1544f24413fa62e0c845184b429eb227e9d [ftrfork] Fix the face order difference between POSIX and Carbon.
8af2a1cd9505d918e0ae83b78ee1556a421f5e37 [truetype] Typo.
427b176893c0d7770d9e712eff688472288d4242 [truetype] Improve handling of buggy embedded bitmap strikes.
2862686996955651538bf9e4481b52d3ff8bad74 [truetype] Don't trust `maxp's `maxSizeOfInstructions'.
274207eb9a0e3bb20edf30e9a62e25120d5d15e5 [sfnt] Ignore invalid magic number in `head' or `bhed'.
d56e544d653b09c657911629557ffc5277a503e3 Add an important comment.
```

and to ttfautohint:

```
$ git log --format=oneline --grep=Hin-Tak
f18b7c859c92111446ca991743dd709e347d0301 tafpgm.c: Fix stem width offset handling in storage area.
```

## What are the "heavily curated" backport forks of SharpFont?

Font Validator uses the ComputeMetrics patches for a few of the
table tests  besides the hinting instruction diagnostics (a.k.a. "rasterization test").
The ComputeMetrics patches are standard parts of FreeType 2.6.1 and
SharpFont v3.1.0. These are used as they are, for about 6 months
after SharpFont v3.1.0, until b06.

Upstream SharpFont had received from another contributor
a large number of very visual-studio centric re-arrangements
and merges related to developments for mobiles and Window tablets,
and has been completely broken regarding building with
open-source tool chains for some time now.
Upstream is aware of the breakage from a few issues I filed -
It breaks in more ways than one.

Hence Font Validator 2.0 and 2.1 uses heavily curated backport forks of
SharpFont before the above mentioned merge, as well as
incoporating a memory-stream patch set
( [patch1](https://github.com/Robmaister/SharpFont.Dependencies/pull/5)
and [patch2](https://github.com/Robmaister/SharpFont/pull/112) )
from yet another contributor which had not been merged.
The memory-stream patch, which can solve the non-ascii file name
limitations of SharpFont when running under genuine windows
(instead of mono), turn out to have stability problems
and was unhooked in Font Validator after 2.0, before 2.1.
In addition to the memory-stream patch, the heavily curated backport forks
of SharpFont also contains a number of Font Validator related
changes. Most of these are filed upstream in various
stages of potential merges.

They are the "v*+fixes" branches on my SharpFont fork on github.

## I don't like C#; can I use Python/Perl instead?

The functionaliy of the hinting instruction analysis is also available under python. See this
[post](http://lists.nongnu.org/archive/html/freetype-devel/2017-03/msg00049.html) for instruction .
You'll need the python code from
[the fontval-diag branch of freetype-py](https://github.com/HinTak/freetype-py/tree/fontval-diag) .

The python interface also being minimal, allows non-opentype font through - e.g. It can be used for analyzing hinting instructions in v1 woff and dfont's, for example.

There is a perl binding of the backend at [the fontval-diag branch of p5-Font-FreeType](https://github.com/HinTak/p5-Font-FreeType/tree/font-diag).

## What about the "Debian Free Software Guidelines"?

I uploaded all the brief analysis results of the ~3000 libre fonts shipped in Fedora 24 in July 2016:
http://htl10.users.sourceforge.net/tmp/FontVal-test-results-2016July/
( The actual posts are [post 1](https://lists.freedesktop.org/archives/create/2016-July/005218.html) ,
[post 2](https://lists.freedesktop.org/archives/create/2016-August/005222.html) ). And on the anniversary, I re-analysed the ~3200 libre fonts shipped in Fedora 26 . The 2017 summary was posted in
[post 3](https://lists.freedesktop.org/archives/create/2017-August/005276.html) .

As of mid-2018, past and present analysis results of the ~3600 libre fonts shipped in Fedora and Unbuntu are posted at
https://github.com/HinTak/FontVal-Tests-at-10pt , for easier navigation.

Debian people are welcomed to look at the reports and contribute to improving libre fonts.

I don't use Debian. I met Ian Murdock a few times in various conferences and meetings; and perhaps had a few dinners and drinks with him among other people, and found him agreeable enough. I think it is quite sad, what happened to him. May he R.I.P.

## Why don't you spend time doing X, what I told you to do?

You are welcomed to make a positive contribution to Font Validator's development,
in many of the ways stated.

Please also see "negative contribution" above.

######

[-](https://github.com/googlefonts/fontbakery-dashboard/issues/1)
[](https://github.com/googlefonts/fontbakery/issues/1297)
[](https://github.com/googlefonts/fontbakery/issues/1270)
[](https://github.com/googlefonts/fontbakery-dashboard/issues/6)
[](https://github.com/googlefonts/fontbakery/issues/1336)
[-](https://github.com/googlefonts/fontbakery/issues/1524)
[-](https://github.com/googlefonts/fontbakery/issues/703)
[](https://github.com/googlefonts/fontbakery/issues/1335)
[](https://github.com/googlefonts/fontbakery/issues/704)
[](https://github.com/googlefonts/fontbakery/issues/1021)
[](https://github.com/google/fonts/issues/1137)
