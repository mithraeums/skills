---
name: review
description: >
  Read a diff for the bugs it adds, and prove each one: a concrete input that breaks, the line
  that breaks, the old behavior it changed. Ranks findings by harm, drops the ones it cannot
  back, and keeps style notes apart from bugs. Use on a branch, a PR, a patch or "the changes
  so far" before they ship, or when the user says "review this / look over my diff / anything
  wrong here". Host-agnostic.
  Trigger: /review, "review this", "code review", "look over the diff", "anything wrong", "check my PR".
---

# review: bugs with proof, not opinions

## 1. Read the whole change
- the diff against its base (`git diff <base>...HEAD`), then the files around each hunk: a
  change is only safe in its context (callers, the other branch of the if, the error path)
- the intent: commit message, PR text, issue. A diff that does something else is a finding
- what it removed: deleted checks and narrowed conditions hide more bugs than new code

## 2. Hunt where bugs live
- edges: empty, one, many, huge, negative, unicode, a path with spaces, a closed stream
- errors: every call that can fail, every early return, cleanup on each path, partial writes
- state: what else reads what this writes; order, races, a cache now stale
- lengths and bounds: buffers, off-by-one, a formatter's return value used as a length
- inputs from outside: injection into a shell, query, path or page; secrets in logs
- the same mistake elsewhere: if one call site got it wrong, check its siblings

## 3. Prove each finding
A finding names the input, the line and the wrong result:
`file:line: <defect>. With <input>, <what happens> instead of <expected>.`
If you cannot say what input breaks it, it is a question, not a finding: ask it as one.
Run the repro when you can; say "unverified" when you cannot.

## 4. Report
```
1. [bug]      src/io.c:88   read loop drops the last chunk when the file ends without a newline
2. [bug]      api/user.py:41 empty name passes validation, crashes the template (repro: name="")
3. [question] cache.go:120  is Invalidate meant to skip the disk tier?
4. [nit]      util.js:9     duplicate of fmtDate in date.js
```
Most harmful first. Bugs, then questions, then nits, kept apart. Nothing found is a valid result:
say what was checked.

## Rules
- No finding without a line. No style opinion dressed as a bug.
- Do not rewrite the change in the review; a one-line fix next to the finding is fine.
- Fixes, if asked: pin each with a test that fails on the old code (see `debug`).

## Notes
Pairs with `debug` (prove and fix) and `ship` (the gates after the review).
