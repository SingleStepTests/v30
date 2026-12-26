# Large-count shift, rotate and ENTER tests

Single-instruction tests using counts beyond the randomized core range (64–255 for shifts/rotates, 31–255 for `ENTER`). See [index.csv](index.csv) for individual cases and [index.json](index.json) for file hashes.

| File                       | Tests | What it tests                                                                                                     |
| -------------------------- | ----: | ----------------------------------------------------------------------------------------------------------------- |
| [C0.0.MOO.gz](C0.0.MOO.gz) |     4 | Testing byte ROL with large immediate counts (64, 127, 128 and 255).                                              |
| [C0.1.MOO.gz](C0.1.MOO.gz) |     4 | Testing byte ROR with large immediate counts (64, 127, 128 and 255).                                              |
| [C0.2.MOO.gz](C0.2.MOO.gz) |     4 | Testing byte RCL with large immediate counts (64, 127, 128 and 255).                                              |
| [C0.3.MOO.gz](C0.3.MOO.gz) |     4 | Testing byte RCR with large immediate counts (64, 127, 128 and 255).                                              |
| [C0.4.MOO.gz](C0.4.MOO.gz) |     4 | Testing byte SHL with large immediate counts (64, 127, 128 and 255).                                              |
| [C0.5.MOO.gz](C0.5.MOO.gz) |     4 | Testing byte SHR with large immediate counts (64, 127, 128 and 255).                                              |
| [C0.6.MOO.gz](C0.6.MOO.gz) |     4 | Testing byte SHL (undocumented /6 alias) with large immediate counts (64, 127, 128 and 255).                      |
| [C0.7.MOO.gz](C0.7.MOO.gz) |     4 | Testing byte SAR with large immediate counts (64, 127, 128 and 255).                                              |
| [C1.0.MOO.gz](C1.0.MOO.gz) |     4 | Testing word ROL with large immediate counts (64, 127, 128 and 255).                                              |
| [C1.1.MOO.gz](C1.1.MOO.gz) |     4 | Testing word ROR with large immediate counts (64, 127, 128 and 255).                                              |
| [C1.2.MOO.gz](C1.2.MOO.gz) |     4 | Testing word RCL with large immediate counts (64, 127, 128 and 255).                                              |
| [C1.3.MOO.gz](C1.3.MOO.gz) |     4 | Testing word RCR with large immediate counts (64, 127, 128 and 255).                                              |
| [C1.4.MOO.gz](C1.4.MOO.gz) |     4 | Testing word SHL with large immediate counts (64, 127, 128 and 255).                                              |
| [C1.5.MOO.gz](C1.5.MOO.gz) |     4 | Testing word SHR with large immediate counts (64, 127, 128 and 255).                                              |
| [C1.6.MOO.gz](C1.6.MOO.gz) |     4 | Testing word SHL (undocumented /6 alias) with large immediate counts (64, 127, 128 and 255).                      |
| [C1.7.MOO.gz](C1.7.MOO.gz) |     4 | Testing word SAR with large immediate counts (64, 127, 128 and 255).                                              |
| [C8.MOO.gz](C8.MOO.gz)     |    28 | Testing ENTER with large nesting levels (31, 32, 63, 64, 127, 128 and 255) across queue states and IP alignments. |
| [D2.0.MOO.gz](D2.0.MOO.gz) |     4 | Testing byte ROL with large CL counts (64, 127, 128 and 255).                                                     |
| [D2.1.MOO.gz](D2.1.MOO.gz) |     4 | Testing byte ROR with large CL counts (64, 127, 128 and 255).                                                     |
| [D2.2.MOO.gz](D2.2.MOO.gz) |     4 | Testing byte RCL with large CL counts (64, 127, 128 and 255).                                                     |
| [D2.3.MOO.gz](D2.3.MOO.gz) |     4 | Testing byte RCR with large CL counts (64, 127, 128 and 255).                                                     |
| [D2.4.MOO.gz](D2.4.MOO.gz) |     4 | Testing byte SHL with large CL counts (64, 127, 128 and 255).                                                     |
| [D2.5.MOO.gz](D2.5.MOO.gz) |     4 | Testing byte SHR with large CL counts (64, 127, 128 and 255).                                                     |
| [D2.6.MOO.gz](D2.6.MOO.gz) |     4 | Testing byte SHL (undocumented /6 alias) with large CL counts (64, 127, 128 and 255).                             |
| [D2.7.MOO.gz](D2.7.MOO.gz) |     4 | Testing byte SAR with large CL counts (64, 127, 128 and 255).                                                     |
| [D3.0.MOO.gz](D3.0.MOO.gz) |     4 | Testing word ROL with large CL counts (64, 127, 128 and 255).                                                     |
| [D3.1.MOO.gz](D3.1.MOO.gz) |     4 | Testing word ROR with large CL counts (64, 127, 128 and 255).                                                     |
| [D3.2.MOO.gz](D3.2.MOO.gz) |     4 | Testing word RCL with large CL counts (64, 127, 128 and 255).                                                     |
| [D3.3.MOO.gz](D3.3.MOO.gz) |     4 | Testing word RCR with large CL counts (64, 127, 128 and 255).                                                     |
| [D3.4.MOO.gz](D3.4.MOO.gz) |     4 | Testing word SHL with large CL counts (64, 127, 128 and 255).                                                     |
| [D3.5.MOO.gz](D3.5.MOO.gz) |     4 | Testing word SHR with large CL counts (64, 127, 128 and 255).                                                     |
| [D3.6.MOO.gz](D3.6.MOO.gz) |     4 | Testing word SHL (undocumented /6 alias) with large CL counts (64, 127, 128 and 255).                             |
| [D3.7.MOO.gz](D3.7.MOO.gz) |     4 | Testing word SAR with large CL counts (64, 127, 128 and 255).                                                     |
