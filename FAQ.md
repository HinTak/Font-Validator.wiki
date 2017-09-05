# I want to help, where do I start?

See https://github.com/HinTak/Font-Validator/issues , https://github.com/Microsoft/Font-Validator/issues , take your pick.

See also issues I filed against SharpFont, mono, etc. For example, the week I packaged for FontVal 2.1.1, I filed 3 issues at Xamarin's
bugzilla on mono, closed one of them with 1 of my 6 pulls. i.e. You can have a go at the other two bugs I filed.

Please also see "negative contribution" below.

# I want to asked you some questions.

Discussion about FreeType happens at [freetype-devel mailing list](https://lists.nongnu.org/mailman/listinfo/freetype-devel). General libre
font related developments happens at [freedesktop CREATE mailing list](https://lists.freedesktop.org/mailman/listinfo/create) .
[@davelab6](https://github.com/davelab6) and [@anthrotype](https://github.com/anthrotype) are usually CC'ed on all FontVal related matters.
In fact they started it -
[post from Cosimo Lupo](http://lists.nongnu.org/archive/html/freetype-devel/2015-06/msg00021.html) and
[post from Dave Crossland](http://lists.nongnu.org/archive/html/freetype-devel/2015-06/msg00025.html) .
I only came in two days later - [first post on FontVal from Hin-Tak](http://lists.nongnu.org/archive/html/freetype-devel/2015-06/msg00038.html) .

Please also see "negative contribution" below.

## What is a "negative contribution"?

A negative contribution is where somebody demands one-to-one explanations and hand-holding walk-throughs. Time spent explaining issues to one person is time lost to the community. This is called a negative contribution.

# The "heavily customized" FreeType backend

## Where is the patch?

The first patch, also known as "b06" afterwards, was posted to freetype-devel for review in July 2016. 
The revised version from Werner Lemberg ( 
http://lists.nongnu.org/archive/html/freetype-devel/2016-07/msg00016.html )
is used essentially unchanged, for all FontVal releases afterwards.

**Note that** b06 is unsafe to be applied to system-wide FreeType. You are welcomed to improve on it to make it safe for public consumption. Everything else depends on it.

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

| Patch set     | git tags      |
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

After "b54", there was a "b66" . Various "b68+x" were never posted; b69 was discussed in freetype-devel
( [b69 discussion thread](http://lists.gnu.org/archive/html/freetype-devel/2017-06/msg00015.html) ).
b69 depends on compiler built-ins (gcc 5+, clang 3.4+). It was the reason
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

Not being afraid of breaking system-wide font-rendering and breaking usage of your own computer
is a significant advantage. Besides, the majority of old users are windows users.
Whereas from download statistics, the majority of users in total are Mac users. There are no known linux users (except me).

People are welcomed to improve "b06" and make it suitable for public consumption. Then discussion about the rest can happen.

## What about the "Debian Free Software Guidelines"?

I uploaded all the brief analysis results of the ~3000 libre fonts shipped in Fedora 24 in July 2016:
http://htl10.users.sourceforge.net/tmp/FontVal-test-results-2016July/
( The actual posts are [post 1](https://lists.freedesktop.org/archives/create/2016-July/005218.html) ,
[post 2](https://lists.freedesktop.org/archives/create/2016-August/005222.html) ). And on the anniversary, I re-analysed the ~3200 libre fonts shipped in Fedora 26 . The 2017 summary was posted in
[post 3](https://lists.freedesktop.org/archives/create/2017-August/005276.html) .

Debian people are welcomed to look at the reports and contribute to improving libre fonts.

I don't use Debian. I met Ian Murdock a few times in conferences and meetings; and perhaps had a few dinners and drinks with him among other people. I think it is quite sad. May he R.I.P.
