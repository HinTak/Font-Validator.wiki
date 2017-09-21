### Caveats

The 3 Rasterer-dependent metrics tests (LTSH/HDMX/VDMX) with a FreeType backend are known to behave somewhat differently compared to the MS Font Scaler backend.
In particular:

HDMX: differ by up to two pixels (i.e. either side)

LTSH: FreeType backend shows a lot more non-linearity than an MS backend; the result with MS backend should be a sub-set of FreeType's, however.

VDMX: The newer code has a built-in 10% tolerance, so the newer FreeType backend result should be a sub-set of (the older) MS result. Also, note that MS 2003 binary seems to be wrong for non-square resolutions, so results differ by design.

On the other hand, the FreeType backend is up to 5x faster (assuming single-thread), and support CFF rastering. It is not known whether the MS backend is multi-threaded, but the FreeType backend is currently single-threaded.

### Unchecked-in hacks:

Mostly these are things Cosimo asked about, which aren't in the public branches.

To get detailed VMDX, drop the tolperc to 0:

```
diff --git a/OTFontFileVal/val_VDMX.cs b/OTFontFileVal/val_VDMX.cs
index 1b3cb1e..071e7bb 100644
--- a/OTFontFileVal/val_VDMX.cs
+++ b/OTFontFileVal/val_VDMX.cs
@@ -28,6 +28,9 @@ namespace OTFontFileVal
 
         bool TestTolerance(int ycalc, int ytable,int dif)
         {
+            if (Environment.GetEnvironmentVariable("DETAILED_VDMX") != null)
+                tolperc = 0;
+
             if (ytable < ycalc - (1 + (dif * tolperc - 1) / 100) || ytable > ycalc + (1 + (dif * tolperc - 1) / 100))
             {
                 return false;
```

To make HDMX less noisy, do this:

```
diff --git a/OTFontFileVal/val_hdmx.cs b/OTFontFileVal/val_hdmx.cs
index 3bc509f..dad7b61 100644
--- a/OTFontFileVal/val_hdmx.cs
+++ b/OTFontFileVal/val_hdmx.cs
@@ -254,6 +254,7 @@ namespace OTFontFileVal
 
                     if (dmd != null)
                     {
+                        bool match_loosely = (Environment.GetEnvironmentVariable("LOOSE_HDMX_MATCH") != null);
                         for (uint i=0; i<NumberDeviceRecords; i++)
                         {
                             DeviceRecord dr = GetDeviceRecord(i, numGlyphs);
@@ -263,6 +264,16 @@ namespace OTFontFileVal
 
                                 if (dr.GetWidth(iGlyph) != dmd.hdmxData.Records[i].Widths[iGlyph])
                                 {
+                                    // skip error if difference is <+-2
+                                    if ( match_loosely &&
+                                         ( ( (dr.GetWidth(iGlyph) < dmd.hdmxData.Records[i].Widths[iGlyph]) &&
+                                             (dr.GetWidth(iGlyph) + 3 >  dmd.hdmxData.Records[i].Widths[iGlyph])
+                                             ) || (
+                                                   (dr.GetWidth(iGlyph) > dmd.hdmxData.Records[i].Widths[iGlyph]) &&
+                                                   (dr.GetWidth(iGlyph) <  dmd.hdmxData.Records[i].Widths[iGlyph] + 3) )
+                                           )
+                                         )
+                                        continue;
 
                                     String sDetails = "rec " + i + ", PixelSize " + dr.PixelSize + ", glyph# " + iGlyph 
                                         + ", width = " + dr.GetWidth(iGlyph) + ", calc = " + dmd.hdmxData.Records[i].Widths[iGlyph];
`
```

I haven't got a good answer for LTSH, and welcome suggestions.

### Annoyances

Table order is case-insensitive sorted in GUI, but case-sensitive sorted in output, both should be sorted consistently.

GUI allows in-memory reports, so CMD does not warn nor abort when output location is invalid, and wastes time producing no output.
Only `-report-dir` aborts on that; no workaround to `-report-in-font-dir` nor temp dir yet.
