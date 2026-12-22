# Contributing to oh-my-models

Thanks for your interest in contributing!

## Commit Message Convention

This project has one very important rule:

**Every commit message must end with a Scooby-Doo quote.**

This is our signature and part of the project's personality.

### Examples

- `feat: add interactive model selector`

  Scooby-Dooby-Doo!

- `fix: resolve type errors in plugin`

  Ruh-roh!

- `docs: improve CLI vs plugin comparison`

  Zoinks!

### Setting up the commit template (recommended)

You can configure git to automatically append the quote by using the provided template:

```bash
git config commit.template .gitmessage
```

This will include a placeholder at the bottom of every commit message you write.

### Accepted Quotes

Any classic Scooby-Doo quote is welcome. Some favorites:

- Scooby-Dooby-Doo!
- Ruh-roh!
- Zoinks!
- Jinkies!
- Like, wow man!
- I would've gotten away with it too, if it weren't for you meddling kids!

## Other Guidelines

- Keep commits focused and atomic when possible.
- Use clear, descriptive commit messages (with the Scooby-Doo quote at the end).
- Feel free to open issues or discussions for bigger changes.

## Beta Testing (for Friends & Early Testers)

`oh-my-models` is not yet published to npm.

**Easiest way:**

```bash
git clone https://github.com/notfixingit3/oh-my-models.git
cd oh-my-models
./scripts/beta-setup.sh
```

The script is designed to be both **idiot-proof for normal users** and **automation-friendly for sysadmins** (supports `--yes`, `--global`, `--dry-run`, environment variables, etc.).

Run `./scripts/beta-setup.sh --help` to see all options.

**Manual workflow (for developers):**

1. Clone + build:

   ```bash
   git clone https://github.com/notfixingit3/oh-my-models.git
   cd oh-my-models
   bun install
   bun run build
   ```

2. Add a `file://` path to your `opencode.jsonc`.

3. Run `bun run dev` while testing.

See the **Beta Testing** section in the README for full details and examples.

**Note:** OpenCode usually requires restarting the session to pick up plugin changes.

Thanks for helping keep the mystery alive! 🐾

Scooby-Dooby-Doo!

## TypeScript toolchain

`bun run typecheck` uses the native TypeScript 7 compiler (`@typescript/native` alias). The `typescript` dev dependency is aliased to `@typescript/typescript6` so that typescript-eslint, which needs the TS 6 programmatic API, keeps working. Do not replace the alias with `typescript@^7` until typescript-eslint supports it.
