# I want to help, where do I start?

See https://github.com/HinTak/Font-Validator/issues , https://github.com/Microsoft/Font-Validator/issues , take your pick. Please also see "negative contribution" below.

## What is a "negative contribution"?

A negative contribution is where somebody demands one-to-one explanations and hand-holding walk-throughs. Time spent explaining issues to one person is time lost to the community. This is called a negative contribution.

# About the "heavily customized" FreeType backend

## Where is the patch?

The firs patch, also known as "b06" afterwards, was posted to freetype-devel . 
The revised version from Werner Lemberg 
http://lists.nongnu.org/archive/html/freetype-devel/2016-07/msg00016.html
has been used essentially unchanged subsequently for all FontVal release afterwards.

Note that b06 is unsafe to be applied to system-wide freetype. You are welcomed to improve on it to make it safe. Everything else depends on it.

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

You do `CFLAGS=-DFT_DIAGNOSTICS ./configure`, and fix a the missing semi-colon.
b06 is equivalent to the git tag https://github.com/HinTak/Font-Validator/releases/tag/snapshot_RELEASE_2016_07_10 and 
https://github.com/HinTak/Font-Validator/releases/tag/snapshot_RELEASE_2016_07_10_empy .


## what about the "Debian Free Software Guidelines"?

I uploaded all the brief analysis results of the ~3000 libre fonts shipped in Fedora 24 in July 2016:
http://htl10.users.sourceforge.net/tmp/FontVal-test-results-2016July/
( The actual posts are https://lists.freedesktop.org/archives/create/2016-July/005218.html 
https://lists.freedesktop.org/archives/create/2016-August/005222.html ). And on the anniversary, I re-analysed the ~3200 libre fonts shipped in Fedora 26 . The 2017 summary was posted in
https://lists.freedesktop.org/archives/create/2017-August/005276.html .

Debian people are welcomed to look at the reports and contribute to improving libre fonts.

I don't use Debian. I met Ian Murdock a few times in conferences and meetings; and perhaps had a few dinners and drinks with him among other people. I think it is quite sad. May he R.I.P.