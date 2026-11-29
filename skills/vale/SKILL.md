---
name: vale
description: Lint prose for AI writing tells with Vale (ai-tells, proselint, STE), then fix the findings. Use when asked to run vale or to check prose for AI tells, and before you push a change to Markdown files.
argument-hint: "[paths, or none for the changed Markdown files]"
allowed-tools: [Bash, Read, Edit, Glob]
---

# Vale

Lint the paths in $ARGUMENTS with Vale and fix what it finds. With no paths, lint the Markdown
files that the current change touches:

```sh
{ jj diff --name-only -r @ 2>/dev/null || git diff --name-only HEAD; git ls-files --others --exclude-standard 2>/dev/null; } | grep -iE '\.(md|markdown)$' | sort -u
```

If both are empty, say there is nothing to lint and stop.

## Steps

1. Check that `vale ls-config` lists `ai-tells` or `STE` under `BasedOnStyles`, and run
   `vale sync` once when it lists neither or vale reports a missing style. Without a config at
   all, follow the README of Coobaha/prose-rules.
2. Run `vale --output=JSON <targets>`. Vale exits 1 when it finds alerts. That is the expected
   result, not a failure. Exit 2 means vale could not run: report the error and stop.
   To check only the lines you edited, filter `vale --output=line <file>`, which prints
   `file:line:col:rule:message`. The default output prints `line:col` under a file header, so a
   `file:line` grep on it doesn't match any line and looks clean.
3. Fix each finding in place. Drop filler, replace overused words with plain ones, cut hedges,
   and replace em-dashes with commas or periods. Keep the author's meaning and leave code blocks
   alone.
4. Skip a finding only when the rule matches a literal use by mistake. List each skipped finding
   with a one-line reason.
5. Run vale again on the same targets. Only the skipped findings may remain.
