# Changelog

All notable changes to this project are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Security — page headers, two old packages gone, and dependency checks (2026-12-29)

Refs #31.

- **Added, every page:** `Strict-Transport-Security`, `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, `Permissions-Policy` and `Content-Security-Policy` headers. The console sent none of them, so another site could have shown it in a frame and tricked someone into clicking. Nothing looks or works differently.
- **Fixed:** the build no longer uses versions of `domutils` and `css-what` with known flaws, two of them high. They only ran while the console was built.
- **Added:** a pull request can no longer add a package with a known high or critical flaw (`dependencies / new dependencies`).
- **Added:** security checks at commit time: `.pre-commit-config.yaml` calls the hooks that all Mzizi repos share. `pre-commit install` turns them on in a clone. They stop a secret or a new Semgrep finding before it is committed.

### Changed — Cloudflare logs, traces and issues are on (2026-12-24)

- The Worker's logs, traces and issues are on. A trace covers one request in
  ten, and stored addresses keep no query, because one can carry a sign-in
  code or an email.

### Changed — sign-in moves to Nyuchi Production (2026-12-18)

The console signs in through the "Mzizi Console" app in the Nyuchi Identity team's Nyuchi Production WorkOS environment. The hosted sign-in is at `accounts.nyuchi.com`, through the Auth API domain `account-api.nyuchi.com`. Production's client ID and hostname are Workers Builds build variables kept as secrets. `.env.example` no longer carries any client ID. People who signed in before must sign up once more: WorkOS keeps users per environment.

### Security — `cargo audit` clean on `Cargo.lock` (2026-12-14)

- `cookie` moves from 0.18.2 to 0.18.4 (`cargo update -p cookie`), clearing
  [RUSTSEC-2026-0594](https://rustsec.org/advisories/RUSTSEC-2026-0594) ("Private cookie nonces can
  repeat in processes that fork", fixed in 0.18.3). 0.18.4 is the current 0.18 release; it includes
  that fix and the 2026-12-11 prefix-parsing corrections. This is the bump Dependabot proposes in #91,
  taken at the latest 0.18 patch.
- `serde_json` moves from 1.0.156 to 1.0.157, clearing
  [RUSTSEC-2026-0649](https://rustsec.org/advisories/RUSTSEC-2026-0649) and
  [RUSTSEC-2026-0650](https://rustsec.org/advisories/RUSTSEC-2026-0650).
- `url` moves from 2.5.8 to 2.5.9, clearing
  [RUSTSEC-2026-0592](https://rustsec.org/advisories/RUSTSEC-2026-0592) ("Stack overflow in
  `Url::origin()` on nested `blob:` URLs"), which the CI `audit` job reported on Dependabot pull
  request #91. `url` 2.5.9 requires `form_urlencoded` 1.2.3, so that moves from 1.2.2 as well. No
  crate is added. Lockfile only.
- `cargo audit` reports no vulnerabilities again. Nothing served changes.

### Changed — staging wording removed from comments (2026-11-28)

Comments in the release and Dependabot workflows no longer describe a `staging` branch; the repo is trunk-based. No behaviour changes.

### Changed — vite-plus 1.6.0 (2026-11-17)

`package.json` raises the `vite-plus` floor from `>=1.4.0` to `>=1.6.0` and `pnpm-lock.yaml` resolves 1.6.0, the release Dependabot's minor-and-patch groups move to. `check`, `lint`, the tests and the full build pass on it. Dev tooling only: nothing the site serves changes.

### Security — `astro` 7.4.12 for GHSA-r3h5-4585-7x3w (2026-11-14, Refs #74)

- `package.json` raises the `astro` floor from `>=7.4.4` to `>=7.4.12`, and `pnpm-lock.yaml` resolves 7.4.12,
  clearing [GHSA-r3h5-4585-7x3w](https://github.com/advisories/GHSA-r3h5-4585-7x3w) (moderate; affects
  5.14.3 to 7.4.6). This ports Dependabot's #74 (7.4.7, opened against `main`, which only takes release pull
  requests) into `staging`, at the latest 7.4 patch, the floor `mzizi-registry` set for the same advisory
  (#679). Astro's own dependencies move with it, including `vite` 8.3.5 to 8.3.8 (astro 7.4.12 needs
  `^8.3.6`) and `rolldown` 1.2.15 to 1.2.19.
- `@astrojs/astro2tsx` (under `@astrojs/check`) moves from 0.1.3 to 0.1.4 in the lockfile. With 0.1.3,
  `rolldown` 1.2.19's WASM binding pulled `@emnapi/runtime` 2.0.0-beta.2 into `astro2tsx`'s peer slot,
  beside `@emnapi/core` 1.11.3, and `astro check` crashed (`this.bridge.setLastError is not a function`).
  0.1.4 depends on `@emnapi/runtime` 1.11.3 itself.
- Checked: `astro check` (0 errors), `vp check`, `pnpm build`, `pnpm test` and `pnpm audit` (no known
  vulnerabilities). Nothing served should change.

### Security — `quinn-udp` 0.5.16 for RUSTSEC-2026-0538 (2026-11-14)

- `quinn-udp` moves from 0.5.15 to 0.5.16 (`cargo update -p quinn-udp`), clearing
  [RUSTSEC-2026-0538](https://rustsec.org/advisories/RUSTSEC-2026-0538) ("Receive loop can spin after a
  truncated datagram"), which the CI `audit` job reported on the 2026-11-14 release pull request (#73).
  Cargo also re-resolves the Windows-only `windows-sys` dependency of `errno`, `quinn-udp`, `rustix` and
  `winapi-util` from 0.52.0 to the 0.61.2 already in the lockfile. No crate is added. Lockfile only.
- `cargo audit` reports no vulnerabilities again. Nothing served changes.

### Security — `cargo audit` clean on `Cargo.lock` (2026-11-12)

- `rustix` moves from 1.1.4 to 1.1.6, clearing RUSTSEC-2026-0486 (an "unsound" warning). Cargo also
  re-resolves the Windows-only `windows-sys` dependency of `errno`, `quinn-udp`, `rustix` and `winapi-util`
  onto the 0.52.0 already in the lockfile. No crate is added. Lockfile only.
- This also records the lockfile update already on `staging` (bc2d7ee, 2026-11-11), which had no entry
  here. It cleared RUSTSEC-2026-0338, -0340 and -0343 (`quinn-proto` 0.11.19), RUSTSEC-2026-0285, -0346,
  -0348 and -0349 (`rustls` 0.23.46), RUSTSEC-2026-0382 (`rustls-webpki` 0.103.16), RUSTSEC-2026-0381
  (`webpki-roots` 1.0.12) and RUSTSEC-2026-0009 (`time` 0.3.47).
- `cargo audit` now reports no vulnerabilities and no warnings. Nothing served changes.

### Changed — the agent guides state the owner's release rule (2026-11-12, [mzizi-dev/mzizi-registry#661](https://github.com/mzizi-dev/mzizi-registry/issues/661))

- `AGENTS.md` and `CONTRIBUTING.md` state the owner's release rule: the owner approves major releases only; minor and patch releases (the `staging` → `main` release PR, its tag and the sync-back into `staging`) and merges of green PRs that have passed review are done by agents following the repo's playbook, without asking the owner (owner, 2026-11-02). "Only the owner releases `staging` to `main`, or an agent the owner has authorised for that release", "Releases are the owner's" and the progress-report line (report ticks never publish, release, merge or deploy without the owner's approval) are replaced with it. Merge method, the merge gate, auto-merge and the changelog rules are unchanged. Nothing served or published changes.

### Security — CI actions pinned to commit SHAs (2026-11-12)

- Every third-party `uses:` in `.github/workflows/ci.yml` now names a full 40-character commit SHA with the
  version as a trailing comment, at the version it already ran: `actions/checkout` v5.1.0,
  `actions/setup-node` v5.0.0, `pnpm/action-setup` v4.3.0, `Swatinem/rust-cache` v2.9.3 and
  `dtolnay/rust-toolchain` at its `stable` branch as of 2026-11-12. A moving tag can be repointed by
  its owner; a SHA cannot. This clears the org `scan` check's mutable-tag finding, so Dependabot's
  actions-group update can land on a pinned base. Nothing is upgraded here; upgrades stay with Dependabot.
- Nothing served changes; only CI does.

### Changed — Dioxus is out of the documented stack (2026-11-04)

- Owner decision, 2026-11-04 ([`mzizi-registry#635`](https://github.com/mzizi-dev/mzizi-registry/issues/635)): "dioxus is out!!!"; components and primitives are Mzizi first, TypeScript second, native (Swift, Kotlin) where those exist. `README.md`, `AGENTS.md`, `CONTRIBUTING.md` and the `package.json` description no longer present Dioxus as the stack; they say the running islands were built on Dioxus, are being removed, and that what replaces them is open for the owner. The Rust island code, `Cargo.toml` and `Cargo.lock` are unchanged and still depend on `dioxus` until that decision lands. Nothing served changes.
- The console reads no Dioxus-specific field from the API; its response types do not reject unknown fields, so a change to the shape the API serves for Rust components does not break it.

### Fixed — release notes when the previous release has no `CHANGELOG.md` (2026-11-01)

- `release_notes.py` treats a previous release with no `CHANGELOG.md` as the first release, as its docstring says. It matched git's "does not exist" message, but in a checkout where the file exists on disk git says "exists on disk, but not in", so the first `main-release.yml` run that met such a tag stopped before tagging. It now asks git directly (`git cat-file -e`).

### Changed — GitHub releases carry the CHANGELOG entries they ship (2026-11-01)

- Owner, 2026-11-01: a release is not done until its tag and its GitHub release, with notes from `CHANGELOG.md`, exist on the merge commit on `main`. `main-release.yml` now opens each release's notes with every `CHANGELOG.md` entry added since the previous `main` release (`.github/scripts/release_notes.py`, adapted from `mzizi-dev/mzizi`), followed by GitHub's list of merged pull requests. Before, the notes were the pull-request list alone.
- A commit that already carries its minor tag but has no release gets one, and a manual run of the workflow on such a commit rewrites its notes from `CHANGELOG.md`, so an earlier release can be corrected.
- Nothing served changes; only the release pages do.

### Security — `undici` at 8.12.2 or later and `zod` at 4.6.6 or later (2026-10-24)

- Two new `pnpm.overrides`, each a minimum with no maximum, clear the high advisories the org `audit` job
  reported through `astro`: `undici@>=8.0.0 <8.12.2` `>=8.12.2` moves `unifont`'s copy from 8.10.2 to 8.12.3
  (GHSA-xjj6-f33q-929c), and `zod@<4.6.6` `>=4.6.6` moves 4.5.4 to 4.6.7 (GHSA-mrhx-c7xc-m3w5). Both are
  build-time dependencies; the console renders as before.

### Changed — `vite-plus` 1.3.0, and every dependency is a minimum (2026-10-21)

- `vite-plus` moves from 1.0.0 to 1.3.0 (oxfmt 0.73, oxlint 1.88, Vitest 5.0.5). Only that tree moves in
  `pnpm-lock.yaml`; the console's own dependencies resolve as before.
- Every entry in `dependencies` and `devDependencies` is now `>=x.y.z` with no maximum, at the version the
  lockfile already resolved (owner, 2026-10-21: "mark packages with minimum acceptable, latest shouldn't be a
  blocker on too old of a version").
- New `pnpm.overrides`, each a minimum with no maximum, clear the high advisories the org `audit` job
  reported through `astro`: `devalue@<5.9.3` `>=5.9.3` (resolves 5.9.4), `http-cache-semantics@<4.3.0`
  `>=4.3.0`, `sharp@<0.35.5` `>=0.35.5`, `source-map-js@<1.2.2` `>=1.2.2` and `vite@>=8.0.0 <8.3.5`
  `>=8.3.5` (astro's vite moves from 8.2.2 to 8.3.5, with rolldown 1.2.15). The console renders as before.

### Added — Dependabot version updates target `staging` (2026-10-21)

- `.github/dependabot.yml` is new: weekly version updates for GitHub Actions and this repository's package manifests, every entry with `target-branch: staging` (owner rule, 2026-10-21: "all dependabot should target staging not main.") and a seven-day cooldown before a new release is proposed.

### Changed

- **The docs say where the console is going, as decided and not built** (`mzizi-console#34`; the
  RFC is open as #35). `README.md`, `AGENTS.md` and `CONTRIBUTING.md` add a section: one Rust
  Worker serves Astro's output, sign-in moves to the server (WorkOS, session cookie), any state the
  console keeps goes in Cloudflare D1, and it depends on the published Mzizi Roots crates with no
  Dioxus in new work. Today the console keeps no database, signs in with client-side AuthKit and
  renders data with Dioxus islands, and the docs still describe that as what runs. The console is
  standalone at its own domain, not a page inside the Nyuchi Console.
- **The API repository is `mzizi-dev/mzizi-api`** (formerly `mzizi-api-gateway`), renamed by the
  owner. The README's ecosystem table also corrects "a pure-Rust Worker": the API is a Hono
  (TypeScript) Worker. `AGENTS.md` gains a short "Branches" section (branch from `staging`).
- **Svelte is named only as the earlier client the console replaced.** The README, `AGENTS.md`,
  `CONTRIBUTING.md`, `Cargo.toml`, `src/api.rs`, `src/island.rs`, `tests/live_shapes.rs` and
  `.github/workflows/ci.yml` now say "the earlier client" or "an earlier mini-app" where they
  named Svelte. The notes on what each earlier client got wrong are kept. No code path, route,
  response or test expectation changes.
