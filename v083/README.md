# EDITKAWA v083 — source update

This commit contains the exact source delta for the supplied EDITKAWA_v082_Source archive. It is not a published GitHub Release or the standalone EXE.

1. Extract the original v082 source archive into a new folder.
2. Run `python apply_v083.py PATH_TO_SOURCE` (the script verifies SHA-256 of every source file before applying).
3. Run `python build.py` from that folder; copy the generated `EDITKAWA_v083.html` to `desktop/` and follow `desktop/BUILD.txt` for the Windows host. Recalculate update.json for any rebuilt executable. The release manifest here refers to the tested cross-compiled binary, not to an arbitrary rebuild.

Centered paired transitions; exact static-frame reuse; adaptive native repeat batches; nested-scene/transition seek prefetch. 93 Node tests passed; Chromium drag/drop and 100-frame color render passed. Linux FFmpeg synthetic 1080p60 H.264 test: 2.627 s vs 1.848 s, identical decoded frame hashes. Windows GPU/WebView2 runtime not tested. See AUDIT_v083.md after applying the patch.
