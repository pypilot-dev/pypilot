# Fixing scheduled CI failures

Hand this file to an AI agent (or follow it yourself) when a scheduled
workflow in this repo goes red without anyone touching the code. Almost every
such failure is the outside world moving: a new release on PyPI, a yanked
crate, a new security advisory. The fix is nearly always a small data or
lock-file commit, never an engine code change.

Read `AGENTS.md` first. Its rules (data schema, commits, no AI trailers) apply
here too.

## 0. Find out what failed

```bash
gh run list --limit 10
gh run view <run-id> --log-failed | grep -E "STALE|error|RUSTSEC|yanked|FAILED"
gh issue list --state open          # failing scheduled runs open a `data-drift` issue
```

Then match the failure to a section below.

| Workflow | Schedule | Fails because |
| --- | --- | --- |
| `supply-chain.yml` (job `cargo-deny advisories`) | daily | a dependency got a RustSec advisory or was yanked: section 1 |
| `data-freshness.yml` | Mondays | `scripts/check_data.py` reports `STALE`: section 2 |
| `live-pypi.yml` (Live PyPI smoke) | manual only | `STALE` from check_data (section 2) or a smoke assertion (section 3) |
| `ci.yml` | push / PR | a real code problem; not covered here |

## 1. cargo-deny advisories (Supply chain)

Log lines look like:

```text
error[vulnerability]: ...   serde_json 1.0.151 ...   ID: RUSTSEC-2026-0649   Solution: Upgrade to >=1.0.157
error[yanked]: detected yanked crate (try `cargo update -p serde`)
```

Fix:

```bash
cargo update -p <crate>                      # one -p per crate named in the log
cargo update -p <crate> --precise <version>  # if the plain update says "Locking 0 packages"
cargo deny check advisories                  # must print "advisories ok"
```

- For a crate family (`serde`, `serde_core`, `serde_derive`), update all of them together.
- Check the new version still builds on the workspace MSRV (`rust-version` in `Cargo.toml`, currently 1.80):
  `curl -s -A pypilot-ci https://crates.io/api/v1/crates/<crate>/<version> | python -c "import json,sys;print(json.load(sys.stdin)['version']['rust_version'])"`
- If the only fixed version needs a newer Rust than the MSRV, or no fixed version exists, **stop and ask the maintainer**. Do not add an `ignore` to `deny.toml` on your own.
- The line `override toolchain ... is not installed` in that job is noise; ignore it.

Verify, then commit only `Cargo.lock`:

```bash
cargo clippy -p pypilot-helper --all-targets -- -D warnings
cargo nextest run -p pypilot-helper
cargo build -p pypilot-zed --target wasm32-wasip2 --release
git commit -S -m "chore(deps): update <crate> to <version>" -m "<advisory IDs or 'was yanked'>, which failed the cargo-deny advisories job. Lock file only."
```

## 2. Stale data tables (`check_data.py`)

Run it locally (takes 2 to 4 minutes, needs network):

```bash
python scripts/check_data.py > check.txt 2>&1; echo exit=$?
grep -B1 -A3 STALE check.txt
```

Exit `0` current, `1` stale, `2` network trouble (retry later, nothing to fix).
`info` lines are never failures. Each `STALE` line names its section in
`[brackets]`. Fix every one, each table in its own `data:` commit.

**Schema rule:** only append rows or change values. Never rename, remove or
retype a field. Keep rows sorted by version and files LF.

### `[conda-forge]` "N package(s) changed platforms"

The most common one. Never hand-edit; regenerate:

```bash
python scripts/gen_conda_forge.py
git diff --stat helper/data/conda_forge_packages.json
```

Commit as `data: regenerate conda-forge table (<what changed>)`, naming the
platform changes from the check output.

### `[tensorflow]` "PyPI has tensorflow X.Y.0; table stops at ..."

Append a row to `tensorflow.releases` in `helper/data/frameworks.json`:

```json
{ "version": "2.22.0", "min_cuda": "12.5" }
```

`min_cuda` comes from the GPU table at
<https://www.tensorflow.org/install/source#gpu>. If the new version is not on
that page yet, read the floor from the wheel metadata:

```bash
curl -s https://pypi.org/pypi/tensorflow/<version>/json | python -c "import json,sys;[print(r) for r in json.load(sys.stdin)['info']['requires_dist'] if 'cuda-runtime' in r]"
# nvidia-cuda-runtime-cu12>=12.5.82  ->  min_cuda "12.5"
```

If that CUDA version has no row in `nvidia.json`, check_data will then flag
`[nvidia]` (see below).

### `[torch]` or `[cuda-index]`

The message prints the row to add, for example
`add a row: {"version": "2.16.0", "cuda_builds": ["cu132", "cu134"]}`. Append
it to `torch.releases` in `frameworks.json`, exactly as printed. If it says
`table says [...], index has [...]`, change that row's `cuda_builds` to the
index list. A new `cuXXX` tag also needs a driver row in `nvidia.json`.

### `[companions]` "torchvision X requires torch>=Y, newer than frameworks.json knows"

Add the torch release first (see `[torch]`); this clears on its own.

### `[extensions]` "<pkg> <version>: no row covers it / wheel platforms ... vs table row ..."

Append a row to that package in `helper/data/cuda_extensions.json`:

```json
{ "version": "0.0.36", "torch": ">=2.10", "platforms": ["linux-x86_64", "windows-x86_64"] }
```

- `platforms`: use exactly the list the check printed (it already accounts for pure-Python wheels and macOS having no CUDA).
- `torch`: only if earlier rows of that package have the field; copy the spec the check printed (`requires torch>=2.10`).
- If the printed platform list looks wrong (empty for a package that clearly has wheels), the checker may be at fault: ask the maintainer rather than writing a wrong row.

### `[nvidia]` "frameworks.json targets CUDA X but nvidia.json has no driver row"

Add a driver row from Table 3 of
<https://docs.nvidia.com/cuda/cuda-toolkit-release-notes/index.html> (minimum
Linux and Windows driver for that CUDA version, GA release only). Copy the
shape of the existing rows. If NVIDIA has not published the exact numbers,
**ask the maintainer**; never guess driver versions. The `info` line about the
driver table not being scrapable is a reminder, not a failure.

### `[python]` "CPython 3.N is released but MAX_MINOR ... is M"

This one is code, not data: raise `MAX_MINOR` in
`helper/src/pypi/pyversion.rs`, run the full test suite and fix tests that
assumed the old ceiling. Commit as `feat(pypi): support Python 3.N`. Ask the
maintainer before pushing.

### `[breakages]` "known_breakages.json names N thing(s) PyPI does not have"

A package or `fixed_in` release in `helper/data/known_breakages.json` was
deleted from PyPI. Change the value to the nearest release that exists (check
it really is fixed). Don't delete the row without asking.

### `[schema]`

Someone broke the schema rule (removed or retyped a field compared with the
last tag). Restore the field. Never "fix" this by changing the checker.

### After any data edit

```bash
cargo nextest run -p pypilot-helper           # tests load the bundled tables
python scripts/check_data.py; echo exit=$?    # must be 0
git commit -S -m "data: <what>" -m "<why: which check failed and the source of the values>"
```

## 3. Live PyPI smoke assertions (`live-pypi.yml`)

If check_data passes but a later step fails, the workflow pins real packages
(`mediapipe==0.10.15`, `tensorflow==2.15.0`, `numpy`) and asserts what the
engine prints. Reproduce locally with `pypilot check <pkg>==<ver>` (note: the
result depends on your OS; CI runs Linux x64).

- "no release of `<pkg>` satisfies `==X`": PyPI deleted that release. Pick
  the oldest remaining release with the same Python range, confirm its wheels
  with `curl -s https://pypi.org/pypi/<pkg>/<ver>/json`, update the pin and
  the error text in the workflow. Commit as `ci: ...`.
- An assertion on the supported range fails while the release still exists:
  the engine may have regressed. That is a real bug: do not loosen the
  assertion, report it to the maintainer.

## 4. Finish

```bash
git log --format=%B | grep -ic co-authored-by   # must print 0
git push origin main                            # separate command: grep -c exits 1 on 0
gh workflow run supply-chain.yml                # re-run whatever failed
gh workflow run data-freshness.yml
gh run list --limit 5                           # wait until they pass
gh issue close <n> --comment "Fixed: <one line per cause>."
```

Rules that always apply:

- Signed commits (`git commit -S`), conventional prefix, a body that says why.
- No `Co-Authored-By` or any AI trailer.
- Never force-push, tag, release or change a version number.
- Never weaken a check, skip a test or add a `deny.toml` ignore to make CI green. If the honest fix is unclear, stop and ask.
