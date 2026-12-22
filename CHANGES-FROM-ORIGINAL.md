# Changes from the original scripts

**Version:** v1.0
**Last updated:** 2026-12-22

Line numbers are those of the original scripts. Line endings are LF. The logic of the hook is unchanged; the only non-comment changes to it are the state folder name and one person's name in a warning sentence.

- context-watch.mjs: original L1-L114 (header comment only) rewritten in plain generic words: ticket and decision numbers, names, local paths and local tool names removed. No code in these lines.
- context-watch.mjs: original L144: state folder name under the temp folder: ticket number dropped (a string value; nothing else depends on it)
- context-watch.mjs: original L179: comment reworded
- context-watch.mjs: original L200: comment reworded (local tool name and commit id removed)
- context-watch.mjs: original L341: warning text: the person's name replaced by "the user's"
- context-watch.mjs: original L351: comment reworded
- context-watch.mjs: original L400: comment: decision number removed
- context-watch.mjs: original L411: comment reworded
- test-context-watch.mjs: original L1-L32 (header comment only) rewritten in plain generic words: ticket and decision numbers, names, local paths and local tool names removed. No code in these lines.
- test-context-watch.mjs: original L46: temp folder prefix: ticket number dropped
- test-context-watch.mjs: original L160: expected warning text updated to match the hook's new wording
- test-context-watch.mjs: original L57: forbidden-words pattern: "her yes" became "your yes"
- test-context-watch.mjs: original L57: forbidden-words pattern: person's name replaced
- test-context-watch.mjs: original L59: planted control text updated to match the pattern above
- test-context-watch.mjs: original L55: comment reworded
- test-context-watch.mjs: original L139: comment reworded
- test-context-watch.mjs: original L141: clean(): dropped the check for the word "coordinator", a term of the original owner's workflow
- test-context-watch.mjs: original L155: comment reworded
- test-context-watch.mjs: original L293: test label reworded
- test-context-watch.mjs: original L296: test label reworded
- test-context-watch.mjs: original L331: test label reworded
- test-context-watch.mjs: original L436: test label: decision number removed
- test-context-watch.mjs: original L442: test label: decision number removed
- test-context-watch.mjs: original L384: test label reworded
- test-context-watch.mjs: original L518: test label reworded
- test-context-watch.mjs: original L357: comment: local reference removed
- test-context-watch.mjs: original L562: comment: ticket number removed
- test-context-watch.mjs: original L716: comment: ticket number removed
- test-context-watch.mjs: original L681: test label: local reference removed
- test-context-watch.mjs: original L618 (2 places): test label and comment reworded
- test-context-watch.mjs: original L621: test label reworded
- test-context-watch.mjs: original L387: macOS portability: traversal id uses forward slashes, which are separators on both systems (same sanitised file name)
- test-context-watch.mjs: original L677: macOS portability: same change for planted fault M7, which would not have escaped the folder on macOS with backslashes
- test-context-watch.mjs: three test labels (B6, M11 planted, M11 caught): "to her" became "to the user".
- Both scripts: the short internal names `her` (the message shown to the person) are code identifiers and are unchanged.
