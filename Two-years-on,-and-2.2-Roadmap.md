# The value of the Font Validator project

## The 2nd anniversary

FontVal 2.0 was tagged about a year after the source was opened. It was released because all of missing parts were re-implemented; and
reached the end of what FreeType could do without significant architectural change and enhancement.

FontVal 2.1 happened a year after 2.0. All of the remaining, difficult-to-implement features of the Microsoft legacy 1.0 backend were re-implemented,
as well as offers FreeType-specific diagnostics.

An overview: about 54 of the 70 types of errors/warnings from the legacy Microsoft 1.0 backend is do-able in not-very-drastically-altered
FreeType. i.e. about 16 were difficult to do and took another year, after the two-week burst to get to b54/FontVal 2.0.
FreeType itself offers about 15 diagnostics which were not in the Microsoft legacy backend.

FontVal 2.1 offers both sets and therefore is also called b70+15.

## The annual survey on state of libre fonts

As part of the pre-release process as well as major changes, the entire sets of 3000+ libre fonts shipped by fedora is thrown at FontVal; result and details were posted in the first year, summary was posted in the 2nd year (FontVal 2.1 started to ship gpg-signed ubuntu linux all-in-one binaries, thus details no longer needed to be posted.) While it is hoped that the community will act on the reports on libre fonts, the annual process provides a metrics about the state of libre fonts.

It is not possible for one person to look at 3000+ reports on libre fonts. (and another 3000+ from proprietary fonts, much of them CJK 
gathered over the years). Nonetheless, some general impressions are gained:

- libre fonts show few flaws, and also fewer interesting flaws, in the hinting department. That's not because libre fonts are better; quite the contrary. That mostly is because libre fonts do not try very hard, compared to the proprietary ones.

- many of the libre fonts are unmaintained or poorly maintained, and being passively carried forward by Linux distros, year after year.

## Unique contributions to FreeType

Werner and I have a mutual understanding that much of FontVal-related enhancement is not appropriate to FreeType's role as a font rendering engine. It therefore will likely never be merged, and perhaps exists permanently as a maintained patch set. Nonetheless, during the 2 years development, these contributions to FreeType were made:

- because the customized backend is periodically cross-compiled for windows and Mac OS X (as well as Linux), build problems for those platforms were discovered. Fixes were offered and/or checked.

- when the massive patch set (currently about 3000 lines to mainly one 8500-line file, the truetype instruction interpreter code) is periodically rebased to track FreeType's development, newly introduced mistakes in surround code were spotted and corrected.

- As part of the pre-release process and major changes, the entire 3000+ libre fonts shipped by Fedora is thrown at FontVal for testing. Bugs in the underlying FreeType code have been spotted that way.

- As part of the "regression" testing against the Microsoft legacy 1.0 backend, results from libre fonts (3000+) and proprietary fonts (also about 3000+, consisting of about 2000+ CJK fonts collected over the years and 700 Apple OS shipping fonts and 300 Microsoft OS shipping fonts)
are compared between the new backend and the old. FreeType's compatibility with proprietary engines is discussed and improved.

- There were miscellaneous improvements per fonts, per subtlety of implementation differences with the proprietary engines (Apple's and Microsoft's), and others.

## User base

Understandably, since it was windows-only, a size-able amount of users are windows users. Somewhat surprisingly, there are **more** mac users. (Obviously a missed opportunity for Microsoft there). There is no known Linux users (except me).
By country, the majority of downloads is from US, followed by Germany
a distance second , then UK. As of mid-September 2017, over 1100 copies had been downloaded, about 40% are Mac users, and also about 40% are US users.

## FontVal 2.2 Roadmap and Release Criteria

FontVal 2.1.x provides official gpg-signed binaries for all 3 major platforms, Windows, Mac OS X and Linux (Ubuntu). They work
well enough as stand-alone all-in-one binaries. Functionally, 2.1 also implements all of the legacy 1.0 backend's feature plus extra
FreeType-specific diagnostics. So FontVal 2.2 is not going to be another annual release, but at least 1.5 year to co-incide
with Fedora 29, if not later.

These are the release criteria for FontVal 2.2:

- Georg Seifert's MacUI code currently lives on the `embedding-ironpython` branch. The MacUI code will be looked at and merged into mainline.
The built-in python interpreter will also be offered as standard when the branch merges.

- also when the `embedding-ironpython` branch get merged (which is branched because of the different versions of IronPython binaries and requirements), have a look at the situation of all the bundled binaries: SharpFont, Georg's quite massive additions of all sort of Mac binaries, IronPython, a few of the windows resource files, webkit-sharp, FreeType, the CHM, etc.

- There are some nasty bugs related to the Windows 64-bit Freetype backend. In the late 2.1.x binary (the `*-x86.zip`),
we divert to the 32-bit backend, but 64-bit windows needs to be properly supported.

- Acculmulated enough micellaneous changes in the C# code to make it worth making a new release.

- open-source fanatics want the full FontVal-FreeType patch set posted. It is simply not suitable for patching against
system-wide desktop FreeType. There is only one Linux user of FontVal (me). It is my code and I do not trust my own code to
try that configuration. The pre-release process of 2.2 will try patching system-wide desktop FreeType, use it to analyse
all of Fedora (29) libre fonts, while normal desktop activities occur, to try to understand the impact of the change
if accidentally and zealously applied. The full patchset will not be posted, if at all, until FontVal 2.2 is tested successfully that way.

**Note:** Apple announced they will stop LD*/DYLD* overrides to stop people hacking their system binaries with custom library overrides.
The Mono people came up with a new and clever way of bundling host-native libraries to cope, without depending on these variables.
The FontVal 2.1.1 binaries (Mac OS X and Unbuntu) were built in the new way, and fully operational without a visible custom freetype hanging
around. It was a very rough ride to try out the new technology, and Christian Demmer offered his help to try my Mac OS X binaries **seven**
times before I did it correctly. He deserves honorary mention in the 2.1.1 release notes. I am offended that people won't even give it a
try and  insist that they need to build freetype themselves on Linux. They do not.
