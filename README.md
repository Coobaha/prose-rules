# prose-rules

Vale rules for prose: the STE style plus the ai-tells and proselint settings we use.

## Use

Add the release zip to `Packages` in your `.vale.ini`. ai-tells and proselint come first, because
the rules here turn them on.

```ini
StylesPath = .vale/styles
Packages = proselint, \
  https://github.com/tbhb/vale-ai-tells/releases/download/v1.37.0/ai-tells.zip, \
  https://github.com/Coobaha/prose-rules/releases/download/v2/alex-prose.zip
```

Then run `vale sync`.

With Nix, the flake gives the Vale version that we test these rules with. Without Nix, install Vale
with `brew install vale`.

```sh
nix run github:Coobaha/prose-rules -- README.md
nix develop github:Coobaha/prose-rules   # a shell with vale
```

## Agent skill

`skills/vale/SKILL.md` tells an agent how to run Vale and fix what it finds. Point the agent at
that file, or copy the folder into its skills folder, such as `~/.claude/skills/vale`.

## Release

The zip's top folder must have the same name as the zip, or `vale sync` fails.

```sh
zip -qr alex-prose.zip alex-prose && gh release create v3 alex-prose.zip
```

Then change the version in the `Packages` URL above.
