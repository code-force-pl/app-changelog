# Code Force — App Changelog

Public release history of the **Code Force** courses app
([main repo](https://github.com/MatZajc/course_platform_2_0)).

Every release is its own file under [`releases/`](releases/) — a dated,
versioned summary of everything that landed on `master` since the previous
release. The app itself does not embed this changelog; this repository is the
single, shareable record of what shipped and when.

## Releases

<!-- releases-index -->
- [v2026.12.30](releases/v2026.12.30.md)
- [v2026.12.29-2](releases/v2026.12.29-2.md)
- [v2026.12.29](releases/v2026.12.29.md)
- [v2026.12.27](releases/v2026.12.27.md)
- [v2026.12.25-2](releases/v2026.12.25-2.md)
- [v2026.12.25](releases/v2026.12.25.md)
- [v2026.12.24-2](releases/v2026.12.24-2.md)
- [v2026.12.24](releases/v2026.12.24.md)
- [v2026.12.22-3](releases/v2026.12.22-3.md)
- [v2026.12.22-2](releases/v2026.12.22-2.md)
- [v2026.12.22](releases/v2026.12.22.md)
- [v2026.12.21-5](releases/v2026.12.21-5.md)
- [v2026.12.21-4](releases/v2026.12.21-4.md)
- [v2026.12.21-3](releases/v2026.12.21-3.md)
- [v2026.12.21-2](releases/v2026.12.21-2.md)
- [v2026.12.21](releases/v2026.12.21.md)
- [v2026.12.18-4](releases/v2026.12.18-4.md)
- [v2026.12.18-3](releases/v2026.12.18-3.md)
- [v2026.12.18-2](releases/v2026.12.18-2.md)
- [v2026.12.18](releases/v2026.12.18.md)
- [v2026.12.17-3](releases/v2026.12.17-3.md)
- [v2026.12.17-2](releases/v2026.12.17-2.md)
- [v2026.12.17](releases/v2026.12.17.md)
- [v2026.12.16](releases/v2026.12.16.md)
- [v2026.12.15-2](releases/v2026.12.15-2.md)
- [v2026.12.15](releases/v2026.12.15.md)
- [v2026.12.14](releases/v2026.12.14.md)
- [v2026.12.10-2](releases/v2026.12.10-2.md)
- [v2026.12.10](releases/v2026.12.10.md)
- [v2026.12.09](releases/v2026.12.09.md)
- [v2026.12.08](releases/v2026.12.08.md)
- [v2026.12.07-2](releases/v2026.12.07-2.md)
- [v2026.12.07](releases/v2026.12.07.md)
- [v2026.12.03](releases/v2026.12.03.md)

## Versioning

Versions are date-based: `vYYYY.MM.DD` (e.g. `v2026.11.23`). If more than one
release happens on the same day, they get a `-2`, `-3`, … suffix.

## How a release is written

1. Every merge to `master` in the main repo adds a pending entry file under
   `docs/changelog/` (enforced by a pre-push hook).
2. At deploy time the pending entries are summarised into one release file
   `releases/vYYYY.MM.DD.md`, linked from the index above.
3. The pending files are then pruned from the main repo — history lives only
   in this repository.

See the `changelog` skill and `docs/changelog/README.md` in the main repo for
the full workflow.
