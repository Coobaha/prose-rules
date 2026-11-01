# prose-rules

Vale rules for prose: the STE style plus the ai-tells and proselint settings we use.

## Use

The repository is private, so Vale can't download a release by URL. Download the zip, then
point `Packages` at it. ai-tells and proselint come first, because the rules here turn them on.

```sh
gh release download v2 -R Coobaha/prose-rules -p alex-prose.zip -D ~/.cache/vale
```

```ini
StylesPath = .vale/styles
Packages = proselint, \
  https://github.com/tbhb/vale-ai-tells/releases/download/v1.37.0/ai-tells.zip, \
  /Users/<you>/.cache/vale/alex-prose.zip
```

Then run `vale sync`.

With Nix, the flake gives the Vale version that we test these rules with. Without Nix, install Vale
with `brew install vale`.

```sh
nix run git+ssh://git@github.com/Coobaha/prose-rules -- README.md
nix develop git+ssh://git@github.com/Coobaha/prose-rules   # a shell with vale
```

## Agent skill

`skills/vale/SKILL.md` tells an agent how to run Vale and fix what it finds. Point the agent at
that file, or copy the folder into its skills folder, such as `~/.claude/skills/vale`.

## Release

The zip's top folder must have the same name as the zip, or `vale sync` fails.

```sh
zip -qr alex-prose.zip alex-prose && gh release create v3 alex-prose.zip
```
