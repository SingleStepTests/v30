# K-selection and CWD regressions

Decimal-adjustment and bit-mask instructions followed by `CWD`, exercising all 16 native microcode `K`-read sites. See [index.csv](index.csv) for individual cases and [index.json](index.json) for file hashes.

| File                       | Tests | What it tests                                                                                                  |
| -------------------------- | ----: | -------------------------------------------------------------------------------------------------------------- |
| [0F10.MOO.gz](0F10.MOO.gz) |     3 | Testing byte TEST1 (CL index) followed by CWD for K-source selection and wrapping bit indices.                 |
| [0F11.MOO.gz](0F11.MOO.gz) |     3 | Testing word TEST1 (CL index) followed by CWD for K-source selection and wrapping bit indices.                 |
| [0F12.MOO.gz](0F12.MOO.gz) |     3 | Testing byte CLR1 (CL index) followed by CWD for K-source selection and wrapping bit indices.                  |
| [0F13.MOO.gz](0F13.MOO.gz) |     3 | Testing word CLR1 (CL index) followed by CWD for K-source selection and wrapping bit indices.                  |
| [0F14.MOO.gz](0F14.MOO.gz) |     3 | Testing byte SET1 (CL index) followed by CWD for K-source selection and wrapping bit indices.                  |
| [0F15.MOO.gz](0F15.MOO.gz) |     3 | Testing word SET1 (CL index) followed by CWD for K-source selection and wrapping bit indices.                  |
| [0F16.MOO.gz](0F16.MOO.gz) |     3 | Testing byte NOT1 (CL index) followed by CWD for K-source selection and wrapping bit indices.                  |
| [0F17.MOO.gz](0F17.MOO.gz) |     3 | Testing word NOT1 (CL index) followed by CWD for K-source selection and wrapping bit indices.                  |
| [0F18.MOO.gz](0F18.MOO.gz) |     9 | Testing byte TEST1 (immediate index) followed by CWD for K-source selection and bit-mask positions.            |
| [0F19.MOO.gz](0F19.MOO.gz) |    18 | Testing word TEST1 (immediate index) followed by CWD for K-source selection and bit-mask positions.            |
| [0F1A.MOO.gz](0F1A.MOO.gz) |     3 | Testing byte CLR1 (immediate index) followed by CWD for K-source selection and bit-mask positions.             |
| [0F1B.MOO.gz](0F1B.MOO.gz) |     3 | Testing word CLR1 (immediate index) followed by CWD for K-source selection and bit-mask positions.             |
| [0F1C.MOO.gz](0F1C.MOO.gz) |     3 | Testing byte SET1 (immediate index) followed by CWD for K-source selection and bit-mask positions.             |
| [0F1D.MOO.gz](0F1D.MOO.gz) |     3 | Testing word SET1 (immediate index) followed by CWD for K-source selection and bit-mask positions.             |
| [0F1E.MOO.gz](0F1E.MOO.gz) |     3 | Testing byte NOT1 (immediate index) followed by CWD for K-source selection and bit-mask positions.             |
| [0F1F.MOO.gz](0F1F.MOO.gz) |     3 | Testing word NOT1 (immediate index) followed by CWD for K-source selection and bit-mask positions.             |
| [0F20.MOO.gz](0F20.MOO.gz) |    12 | Testing ADD4S followed by CWD across zero, unadjusted, decimal-correction and multi-byte carry cases.          |
| [0F22.MOO.gz](0F22.MOO.gz) |    12 | Testing SUB4S followed by CWD across zero, unadjusted, decimal-correction and multi-byte borrow cases.         |
| [0F26.MOO.gz](0F26.MOO.gz) |    12 | Testing CMP4S followed by CWD across zero, unadjusted, decimal-correction and multi-byte borrow cases.         |
| [27.MOO.gz](27.MOO.gz)     |    28 | Testing DAA followed by CWD across adjustment thresholds, AF/CF combinations and decimal/bit-mask transitions. |
| [2F.MOO.gz](2F.MOO.gz)     |    25 | Testing DAS followed by CWD across adjustment thresholds, AF/CF combinations and DAS-to-DAA transitions.       |
| [37.MOO.gz](37.MOO.gz)     |    13 | Testing AAA followed by CWD across adjustment states, AH sign-boundary crossings and AAA-to-AAS transitions.   |
| [3F.MOO.gz](3F.MOO.gz)     |    13 | Testing AAS followed by CWD across adjustment states, AH sign-boundary crossings and AAS-to-AAA transitions.   |
| [99.MOO.gz](99.MOO.gz)     |     4 | Testing NOP followed by CWD as baseline sign-extension controls (AX=0000h, 7FFFh, 8000h and FFFFh).            |
