# Notes for the reviewer

Guidance for the reviewer with a shell. That is `pi-review` in CI, and it is also
`claude-review` since it was given one (2026-11-26). Read `AGENTS.md` and the spec row the
change cites first; this file says only where your turns are worth spending.

## When both readers run

While `claude-review` reads the pull request alongside you, do not spend turns on any of
this. It is the whole of what the other reader does, and it reads faster than you do.

- `CHANGELOG.md` and docs prose, and whether the paperwork a change owes is present.
- Whether a spec row exists, and whether a test name cites its ID as a whole component.
- Test titles, test names, and "this title claims more than its assertions check".
- Workflow YAML: permissions, action versions, timeouts, concurrency groups.
- Style, structure, "consider extracting", speculative performance.

It has no shell of its own beyond the one it was given on 2026-11-26 and keeps (decision 164), so
between the two of you the difference worth paying for is not the tool list but which half each of
you owns: that list is the other reader's, and the running below is yours. Spend your turns where
it applies.

## When you are the only reader

`pi-review` never starts on a pull request whose files are all under `docs/research/` or are
`CHANGELOG.md`, because its `paths` filter excludes them (the carve-out in decision 144). On
one of those, `claude-review` is the only reader, so it does that list as well as this one.
Nothing else is looking at the paperwork, the spec rows or the workflow YAML on that pull
request, and skipping them is a silent gap rather than a saved turn.

## What to spend your turns on

Run the thing. A finding you demonstrated outranks three you reasoned about, and the two
real bugs this reviewer has found on this repository both came from running the code the
pull request gave it and doing that code's arithmetic.

1. **Reproduce the bug the pull request says it fixed.** The checkout is the head, and it
   stays untouched: copy it elsewhere (`git archive HEAD | tar -x -C /tmp/lyra-revert`, or a
   `git worktree` under `/tmp`), revert the fix there, and run the test that is supposed to
   guard it. Put the failure in the comment. A regression test that passes against the code
   it was written to catch is the most common real defect in this repository.
2. **Run the gate step the pull request reports.** The fuzz target, the suite, the script.
   Compare what it prints to the figures in the body. A body that does not match the tree is
   a finding; a body that matches it is a reason to trust the rest.
3. **Derive the arithmetic.** Any comment that asserts a count, a byte length, a boundary, a
   budget or a timeout is a claim you can check by computing it. Both real bugs found here
   were an off-by-a-few at an edge: a cap of 200 measured against 201 bytes, a marker
   measured wider than the one the entry would carry.
4. **Ask of every new test: delete the changed lines. Does it still pass?** If it does, the
   test is not testing the change, whatever its title says.
5. **For anything that decides green or red, read the exit code and the report shape it
   reads.** A script that reports success on a failed run is the highest-severity finding
   this repository has, because the gate is the definition of done and this is the failure
   that makes the gate stop meaning anything.

## Reporting

Post only what you ran, with the command and its output. If you could not reproduce
something, say so in one line, or drop it. Two demonstrated findings beat ten plausible ones,
and "nothing found" is a good review when it is true.
