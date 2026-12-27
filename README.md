# TgaOpaqueBerth

[配布ZIPをダウンロード](./TgaOpaqueBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


Reversible, offline conversion of **explicitly opaque** 32-bit TGA 2.0 (BGRX) into 24-bit truecolor BGR. A fourth stored byte is not necessarily alpha. This tool requires two existing signals to agree that it is not: image descriptor attribute-bit count = 0 and extension Attributes Type = 0. No opacity is guessed from pixel values.

In sixteen synthetic raw/RLE cases across all four origins, Pillow and ImageMagick already displayed these files opaque. Blender 4.3.2 loaded the unused X bytes as alpha, giving **2,401 incorrect alpha pixels** in the original cases. The 24-bit candidates fixed every one while all RGB pixels matched the independent oracle. The tool keeps every X byte, one per stored sample, in a separate reversible receipt; RLE packet controls and original BGR bytes are kept exactly, with no packet re-encoding.

日本語（配布ZIP内: README.ja.md） · Diagram（配布ZIP内: docs/opaque.svg） · Verification（配布ZIP内: docs/verification.md）

## Run
Python 3.10+ standard library only. No additional dependencies or network needed for the converter.

~~~sh
python3 tga_opaque_berth.py check examples/native/raw-d0/source.tga
python3 tga_opaque_berth.py fix examples/native/raw-d0/source.tga fixed
python3 tga_opaque_berth.py restore fixed/candidate.tga fixed/receipt.json restored.tga
~~~

Use a fresh output directory and absent restore destination. READY = 32-bit explicitly opaque conversion possible; NOOP = supported already-24-bit opaque file; HOLD exit 2 = unsupported/ambiguous. Successful fix writes candidate.tga, receipt.json and report.json. The original is not overwritten. Keep receipt and candidate together, and keep the original separately as a backup. The receipt contains exact original X data and both SHA-256 digests; it is not a backup of a lost candidate or an authentication signature.

## Supported profile
TGA 2.0 with exact signature/footer, single exact 495-byte extension immediately after pixel payload; no Image ID, color map, developer area, auxiliary offset table, thumbnail or scan-line offsets, nonzero key color or half-empty aspect/gamma ratio. Raw type 2 and row-bounded RLE type 10, 24/32-bit truecolor, four image origin flags, dimensions 1–4,096 with <=4,000,000 pixels and <=32 MiB file size. Attribute count exactly zero; extension Attributes Type exactly zero. Dimensions, origin, BGR values, packet-control bytes, extension bytes and footer signature are preserved. Only pixel depth and extension offset are changed along with moving existing ignored X bytes into the receipt. No color adjustment, alpha premultiplication/unpremultiplication, orientation transform, packet regrouping or lossy pixel operation.

HOLD for useful, undefined, premultiplied or contradictory alpha metadata even if all fourth bytes happen to be 255. Also HOLD for missing extension, structural mismatch, nonempty Image ID (native compatibility counterexample), unsupported or extra areas, reserved/interleaved descriptors, row-crossing packets and truncated/trailing data. No guessing or repair of missing metadata.

## Evidence
Independent oracle: 960 cases (768 READY/192 NOOP), 330,579 pixels, 3,521 original RLE packet controls, 765,660 retained stored BGR bytes, 210,015 X bytes retained in receipts, 1,496,636 original bytes restored exactly. Separate 42 input and 12 receipt HOLD checks.

Actual installed Pillow 13.0.0, ImageMagick 7.1.1-43 Q16, Blender 4.3.2: 16 examples × source/candidate/independently written opaque reference/restored × 3 readers = 192 reads, 2,915 pixels per variant set, 139,920 RGBA bytes observed. Pillow/IM original opaque correctness preserved. Blender original alpha mismatch 2,401 → 0; no RGB mismatches. An additional nonempty-ID control in each depth remains HOLD (35 RGB pixel mismatches each in this ImageMagick build; zero when only ID removed in a controlled synthetic comparison). Six alpha controls HOLD. See the verification record for reader-specific limits and precise evidence.

~~~sh
sh tests/verify_release.sh replay
~~~

Full replay requires Python with Pillow, ImageMagick convert and Blender; the core does not. It generates synthetic images itself and compares all artifacts byte-for-byte with the recorded examples. Native outputs may differ on other builds. No real images, third-party assets, audio, or personal data are included. MIT original code and synthetic examples.
