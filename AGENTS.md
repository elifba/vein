# Goya

Goya contains PDF, image, SVG, and print libraries for Blood. Use the `goya` root namespace for packages (for example,
`goya.pdf`). Each package owns its API, tests and dependencies. Keep application policy and host I/O in the caller.

## Blood

- Use the standard installation under `~/.blood` for local work. Invoke `blood` through PATH. Check the resolved
  executable and `blood toolchain list` if the version is unexpected. Use a source checkout only for reference.
- Honor the version in `workspace.blood`. Use the compiler, `std-store`, guides and skill from that version together.
  Read `~/.blood/toolchains/v<VERSION>/share/skill/SKILL.md` before editing Blood code.
- At the start of Blood work and before release, compare the project pin with the installed default and the latest
  release. Run `blood update --check` and `blood pkg update --dry-run`. Inspect Git pins separately. Report failed
  checks as unknown. A rollout can delay an available release.
- Keep upgrades separate from feature work. Use `blood update` to update the host default. For a project upgrade, follow
  `blood guide upgrading`. Read the target release notes, `UPGRADE.md` and `api-diff.txt`. Save the old pin, use the
  target compiler, update the lockfile and preview the rewrite before applying it in a clean tree. Review the pin, API
  changes and capability grants. Verify a frozen build with the locked dependencies.
- Search `std` with `blood map --sig`, then check official packages with `blood pkg search`. Use idiomatic Blood
  ownership, typed failures and contracts. Keep public types independent of implementation dependencies.

## Upstream code

- Give each operation one owner. Use the public API of the locked dependency. A missing accessor does not justify
  copying, translating or independently implementing the subsystem that owns the data. This also applies to fixes from
  reviews and to code outside `vendor/`. Never patch the installed toolchain or its dependency cache.
- Track confirmed upstream defects and API gaps in `.local/doc/memo.md` for later reporting to the maintainers.
  Reproduce each problem in a small external consumer. Search open and closed issues. Record the existing issue and any
  new evidence, or write a separate GitHub issue draft using the upstream template.
- A local fix does not close the upstream report. When the user authorizes submission, retest on the latest release or
  development branch and check for duplicates again. Report each remaining problem upstream. Add new evidence to an
  existing issue when possible. Use the private channel for security reports. Record the URL, status and eventual
  replacement of the local code in the memo.
- Keep any temporary adapter private and small. Document the version, assumption and removal condition. Test the
  assumption and the result through the public API. Recheck both before changing a pin. If the adapter cannot preserve
  correctness or resource limits, stop and report the gap.
- Get approval before adding or expanding a vendored copy. Keep the smallest necessary unit and its tests under the
  consuming package's `vendor/` directory. Keep declarations private. Record the license, source path, exact commit,
  local changes and removal condition with the copy. At each upgrade, compare upstream fixes and test replacement.
- Limit changes to vendored code to those required for integration. Preserve upstream algorithms and control flow.
  Measure performance ideas in isolation and report reproducible gains upstream. Keep local optimizations out of the
  vendored copy. Compare the retained code with its pinned source during review.

## PDF

- Follow the applicable PDF standard. Use the official `pdf` reader. Keep the content interpreter and writer in Goya.
  Toji owns prepared document semantics, including manifests, baselines and preview invalidation.
- Only the official reader selects xref entries, generations, offsets and trailer revisions. Do not parse them again in
  Goya. The approved copy in `pdf/vendor/blood` covers content tokens and their tests only.
- Preserve the exact input on a no-op. On an edit, protect original operands and live data, omit unreachable objects,
  compress changed streams losslessly and validate the result. Use one writer. Never silently repair input.
- Bound work on untrusted data. Keep page counts independent of content decoding. Test ordinary PDFs as well as Toji
  inputs. Check PDF conformance and application behavior independently.
- Run `blood test`, `blood check` and `blood lint`. Check the public API from a separate consumer on native and WASM.
  Use fixed seeds and bounded verification for invariants. Run affected Toji end-to-end comparisons when integrated. For
  changes to preparation, measure time, memory, output size and fidelity through validation and reopen.
