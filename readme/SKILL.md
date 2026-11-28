---
name: readme
description: >
  Write or refresh a README that matches what the program actually does today: install steps
  that work, commands and flags as the binary spells them, a first run a stranger can follow,
  nothing promised that is not built. Checks every claim against the code or a run, in the
  project's own voice. Use for a new project, before a release, when the docs drifted, or when
  the user says "write the readme / update the docs / is the readme right". Host-agnostic.
  Trigger: /readme, "write the readme", "update the readme", "docs are stale", "is the readme right".
---

# readme: docs that match the binary

## 1. Learn the real thing
- run it: `--help`, the version, the first thing a new user would type
- read the build, the config keys and the flags in the source, not an old README
- note the voice of what exists (casing, tone, punctuation) and keep it

## 2. The order a stranger needs
1. one line: what it is and who it is for
2. install: the shortest working path first, then others (package manager, from source)
3. first run: a copy-paste example and what it prints
4. everyday use: the commands and flags people reach for, as a short list
5. config: where it lives and the keys that matter, with defaults
6. how it is different, if it is (one short section, facts not adjectives)
7. license, and where to report a problem
Keep long reference material in its own file and link it.

## 3. Check every claim
- each command and flag: run it or find it in the source; fix or drop the ones that fail
- each install path: it ends with a working binary on a clean machine, or it goes
- versions, sizes, badges, screenshots: current, or removed
- each promise ("fast", "private", "no dependencies"): true as written, or reworded
- links resolve

## Rules
- No roadmap, "coming soon" or planned features: a README describes what ships.
- Short beats complete: link out instead of growing a wall.
- Leave the project's existing sections and voice alone unless they are wrong.
- Report what you changed and what you could not check.

## Notes
Pairs with `sync` (the same fact in many files) and `ship` (docs match reality is a gate).
