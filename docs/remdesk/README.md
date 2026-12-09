# remdesk

Personal portable Windows x64 remote desktop based on [RustDesk](https://github.com/rustdesk/rustdesk) (AGPL-3.0).

- Upstream pin: tag `1.5.4`, commit `244a2dc3e66453747902824b618f5a73dfd17d80`. Branch `main` starts exactly there; `master` mirrors upstream.
- Plan: [IMPLEMENTATION_PLAN.md](IMPLEMENTATION_PLAN.md)
- CI: `.github/workflows/remdesk-windows.yml` builds the Windows x64 folder build and portable exe, unsigned, with SHA-256 sums, as a workflow artifact.

All changes from upstream are listed in `UPSTREAM_CHANGES.md` (added in Phase 3).

## Upstream CI files removed

`ci.yml` and `flutter-ci.yml` are deleted on `main` because they build every platform on each pull request. `remdesk-windows.yml` replaces them for this fork. Other upstream workflows only run on tags, a schedule, or by hand.
