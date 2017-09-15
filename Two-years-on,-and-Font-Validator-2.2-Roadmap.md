# The value of the Font Validator project

## The annual survey on state of libre fonts

FontVal 2.0 was tagged about a year after the source was opened. FontVal 2.1 happened a year after 2.0.

As part of the pre-release process as well as major changes, the entire sets of libre fonts shipped by fedora is thrown at FontVal; result and details were posted in the first year, summary was posted in the 2nd year (FontVal 2.1 started to ship gpg-siged ubuntu linux all-in-one binaries, thus details no longer needed to be posted.) While it is hoped that the community will act on the reports on libre fonts, the annual process provides a metric about the state of libre fonts.

## Unique contributions to FreeType

Werner and I have an understanding that much of FontVal-related enhancement is not appropriate to FreeType's role as a font rendering engine. It therefore will likely never be merged, and perhaps exists permanently as a maintained patch set. Nonetheless, during the 2 years development, I have made these contributions:

- because the customized backend is periodically cross-compiled for windows and Mac OS X, build problems for those platforms were discovered. Fixes were offered or checked.

- when the massive patch set (currently about 3000 lines to mainly one 8500-line file) is rebased to track FreeType's development, newly introduced mistakes in surround code were spotted and corrected.



 



- The windows 