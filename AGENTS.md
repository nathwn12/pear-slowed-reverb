# AGENTS.md — pear-desktop

Electron (electron-vite) desktop wrapper around YouTube Music. `src/` is renderer + main + preload; per-plugin dirs under `src/plugins/`.

## Toolchain

`pnpm` scripts work here. Proved on 2026-11-29 with `pnpm lint 2>&1 | Select-Object -First 20` (pre-run install resolved the workspace; no `ERR_PNPM_PATCH_FAILED`) and `pnpm check 2>&1 | Select-Object -Last 25; "PIPE_EXIT=$LASTEXITCODE"` (exit 0 after the config typing fix). The old "the kuromoji patch is broken, never run pnpm" doctrine was false; do not revive it.

For a single tool, the local bins work; on Windows use the `.cmd` shims (`electron-vite.cmd`, `electron-builder.cmd`, `del-cli.cmd`) because the extensionless `node_modules/.bin/*` files are bash shims.

## Commands

- Use `pnpm check` for the gate; its script order is `lint` + `format:check` + `typecheck`. The linter/formatter is **oxlint/oxfmt** (`oxlint --type-aware src`); the README has no eslint badge (`git grep -n -i eslint -- README.md AGENTS.md docs-check.json` exits 1).
- Tests: Playwright (`playwright test`), heavy e2e — run focused, not the suite, for plugin changes. This is a separate command from `check`; README owns the command list.
- Dev: `pnpm dev` wraps `electron-vite dev --watch`.

## Dist: stub vs offline installer (matters!)

- `dist:win:x64` = **nsis-web: a ~680 KB stub** that downloads the ~113 MB payload at install time. `dist:win` builds all win targets incl. portable.
- Full offline installer = `electron-builder --win nsis:x64 -p never` (~115 MB, payload bundled). Output is `./pack/` (see `electron-builder.yml`).
- The stub's download URL is baked at build time from the publish config, defaulting to `package.json` `repository` (upstream). For a fork release: `--config.publish.provider=github --config.publish.owner=<fork>` when building the stub, and the release **tag must equal the app version** (`releases/download/v<version>/…`), otherwise the stub 404s.
- `-p never` builds locally; `release:*` scripts use `-p always` (publishes to GitHub — never run without explicit order).

## Release (fork): verify the published channel

- The tag/app-version rule lives in README; the practical consequence here is that a wrong tag makes the stub 404.
- `gh` in this checkout resolves to `pear-devs/pear-desktop` (`gh repo view --json nameWithOwner,url`), and `gh release view <old-tag> --json tagName,url` answered with an upstream URL. Scope every release command with `-R nathwn12/pear-slowed-reverb`.
- The published Windows installer is the named `.exe` from README, not a `7z`: `gh api repos/nathwn12/pear-slowed-reverb/releases/latest --jq '{tag:.tag_name,assets:[.assets[].name]}'` lists it. After an overwrite, download that installer from `releases/download/v<version>/…` and hash-compare against `pack/`; a local build alone is not proof.

## Plugins (the usual task here)

- One dir per plugin: `src/plugins/<name>/` with `index.ts` (`createPlugin` from `@/utils`), optional `panel.ts`, `engine.ts`, `worklet.ts`, `style.css` imported as `./style.css?inline`.
- **No registry file**: discovery is the build-generated `virtual:plugins` module (glob over `src/plugins/`). Adding/removing a dir is sufficient — nothing else to register.
- Renderer plugins get `peard:audio-can-play` with `{ audioContext, audioSource }` (see `src/renderer.ts`); check how `precise-volume` uses `on-hover` before inventing new show/hide CSS.
- Ship `enabled: false` in default config; never force `pointer-events: auto !important` on app containers (it eats all clicks — use the app's own hover/class gating).
- i18n: add `plugins.<name>` keys to `src/i18n/resources/en.json` only, alphabetical; `fallbackLng: 'en'` covers the other ~67 locales.

## Hygiene

- Never commit `.opencode/state/` (session scratch) — keep `/.opencode/state/` in `.gitignore`.
- `pack/`, `dist/` are build outputs, never commit.
