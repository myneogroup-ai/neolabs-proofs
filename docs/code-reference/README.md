# Code reference

An explanation, in plain words, of the source code of NEO AI Evaluations proofs: one page for each file, one entry for each function, class, constant and type.

| Part | Files | Named elements | Without explanation | Guide |
|---|---|---|---|---|
| [The verifier and its tools](proofs/README.md) | 20 | 147 | 0 | [How an evidence pack is checked](proofs/guides/01_HOW_A_PACK_IS_CHECKED.md) |

## Who wrote what

- **Facts** (place, signature, users, calls, tests) are read from the code by a tool.
- **Notes** and guides were written by Claude, an AI, from the code. No engineer of the product has reviewed them.
- **Source comments** were written by the developers and are copied as they are. They were not compared with the code one by one.

A name explained only by a source comment is counted as explained. "Seen used by" is a search of names: an empty list does not prove that code is unused. Nothing here says that a feature is live.

## When the code changes

Each note keeps a fingerprint of the code it explains. When the code changes, the text stays and its page says "To read again".

The tool that writes these pages is not part of this repository. Never edit `files/` or `coverage.json` by hand: change the notes or the guide, then ask NEO AI to write the pages again.
