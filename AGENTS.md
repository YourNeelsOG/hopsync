# Hopsync: rules for coding agents

Hopsync moves files between SSH servers, fast, from a web UI or a CLI. It is one Rust binary with the
React UI compiled in. The far side needs only an SSH account with SFTP.

These rules apply to every agent working in this repository. [CONTRIBUTING.md](CONTRIBUTING.md) has
the branch and pull request steps, for people and agents alike.

## 1. Research before choosing

- Do not guess about a crate, protocol or technique. Compare at least two maintained options: activity,
  RustSec advisories, license, dependency footprint and benchmarks.
- If reading does not settle it, measure with a small throwaway spike.
- Write the decision and its reason in the pull request description.

## 2. Think through the edge cases

- List them before you write code: network drops, full disk, permission errors, source files that change
  mid-transfer, odd file names, symlinks, huge trees, empty files, restarts mid-job, slow or hostile
  servers, SSH server limits. Handle each one, or document why not.
- Every bug fix comes with a test that fails without the fix.

## 3. Security

Hopsync holds SSH credentials for many servers. Treat it as a high-value target.

- Never store secrets in plaintext. Never log secrets, keys, passwords, tokens or auth headers.
- Always verify and pin SSH host keys. A changed host key is a hard failure.
- Confine every local and remote path to its configured roots. No path ever reaches a shell.
- No endpoint, setting or plugin may run an arbitrary command.
- The web UI requires authentication from first start. There is no default password.
- Keep dependencies few, well known and pinned by the lockfiles. Never fetch code or UI assets at
  runtime.
- Changes to auth, secrets, SSH, path handling, the API or packaging need a security review before
  merge. Say so in the pull request.

## 4. Performance budget

- Memory stays bounded: fixed-size buffer pools with backpressure. Never read a whole file into memory.
- Keep the page cache clean: drop pages after streaming.
- No extra disk I/O: no temporary copies, and no read-back unless the user turns on verification. Hash
  inline while streaming.
- A performance regression is a bug. Benchmarks are in `benches/`.

## 5. Keep what works

- Do not remove or weaken working code, tests, security checks or performance safeguards unless the
  change requires it. If it does, give the reason in the pull request.
- Never delete a test to make a change pass.
- Before you change a subsystem, read its module comment and its tests.

## Where things are

| Path | What |
|---|---|
| `crates/hopsync/src/engine.rs` | Transfers. `plan.rs`, `pool.rs`, `localio.rs`, `journal.rs`, `tune.rs` and `governor.rs` support it |
| `crates/hopsync/src/ssh.rs`, `sftp.rs`, `hostkeys.rs`, `paths.rs` | Connections, host-key pinning and path confinement |
| `crates/hopsync/src/daemon.rs`, `service.rs`, `api.rs`, `store.rs` | `hopsync serve`: listeners, jobs, JSON API and database |
| `crates/hopsync/src/auth.rs`, `vault.rs`, `tls.rs` | Login, sealed secrets and HTTPS |
| `crates/hopsync/src/main.rs`, `setup.rs`, `client.rs` | CLI, installation and the CLI's link to the daemon |
| `crates/hopsync/web` | React UI. `build.rs` compiles its `dist` into the binary |
| `crates/hopsync/tests` | Integration tests, many against a real `sshd` |
| `contrib/release`, `install.sh` | Release packaging and the installer |
| `docs` | Benchmarks, security reviews and the hard-drive throughput design |

## Checks

Run these before you say a change is done, and report what they printed:

```bash
cargo fmt --all --check
cargo clippy --workspace --all-targets --locked -- -D warnings
cargo test --workspace --locked
cargo audit
cargo deny check
```

For web UI changes, also run these in `crates/hopsync/web`:

```bash
pnpm install --frozen-lockfile
pnpm audit
pnpm typecheck
pnpm test
pnpm build
pnpm e2e    # needs a release build of hopsync, sshd and Python playwright
```

Tests that need `sshd` skip themselves when it is missing. A pass without it does not cover SSH.

## Git

- Branch from `dev` and target `dev`. `main` holds releases, and only the maintainer changes it.
- Never force-push, rewrite published history, merge, tag or release unless the maintainer asks.
- Never commit secrets, or results that name a real server or account.
