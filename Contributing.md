# Contributing

> 🌍 **English translation is auto-generated on release.** See the [French version](Contributing.fr) for the current complete page.

Development setup, commit conventions, PR rules (target = `develop`), i18n requirements, and testing expectations.

<!-- AUTOGEN:NARRATIVE:START -->
## Contributing

WorkPilot AI accepts contributions through pull requests, all targeting **`develop`**, never `main` — `main` is reserved for releases. Start with [docs/CONTRIBUTING.md](docs/CONTRIBUTING.md) for development setup, code style and test expectations.

### Workflow at a glance

| Step | Detail |
|---|---|
| Branch | Cut from `develop` |
| Target | `develop` (never `main`) |
| Release | Automatic — the release autopilot merges `develop` into `main` |
| Versioning | Computed from merged pull requests (major, minor or patch) |

### How releases happen

New versions are published on their own, at most once a day. The release autopilot inspects the pull requests merged since the last tag, computes whether the change is major, minor or patch, writes the version's documentation, and merges `develop` into `main`. Contributors don't need to manage version numbers or changelog entries by hand for this process — it runs automatically once conditions are met.

### Getting involved

- **Issues** — [report a bug or request a feature](https://github.com/krovomi/WorkPilot-AI/issues)
- **Discussions** — [ask a question](https://github.com/krovomi/WorkPilot-AI/discussions)
- **Wiki** — user guides, refreshed after each release

### Security

Vulnerabilities must never be reported through a public issue. Follow the disclosure process in [docs/SECURITY.md](docs/SECURITY.md) instead, which covers supported versions and how to report responsibly.

### License note for contributors

WorkPilot AI is licensed under **AGPL-3.0**. Any modification you distribute, or any version you run as a service, must also be open source under AGPL-3.0. This applies to contributions merged into the project as well as to forks or derivative services built on it.
<!-- AUTOGEN:NARRATIVE:END -->

---

➡️ Continue: [Troubleshooting](Troubleshooting)
