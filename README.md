# MagicBot

A public Discord bot for game statistics, built on the `bottools` library
(`io.github.spartanlaboratories:bottools-*`, from
[SpartanLaboratories/KotlinBottools](https://github.com/SpartanLaboratories/KotlinBottools)).
It links game accounts to Discord users, shows profiles and recent matches, posts new matches
and patch notes to subscribed channels, and ships every plugin the library provides: reaction
roles, math, admin, weather and feeds. Dota 2 comes first, through OpenDota; Marvel Rivals,
Path of Exile 2 and No More Room in Hell follow as later releases.

## Status

Planned, not yet built. This repository was created on 2026-10-20 to hold MagicBot's issues
and documents while the library is under construction. Its code arrives with
[Phase 13](https://github.com/SpartanLaboratories/MagicBot/issues/1), once the library's
runtime, storage and HTTP modules exist. Until MagicBot `1.0.0` there is nothing to run.

- The plan of record is the library's roadmap:
  [`docs/plans/1-bottools-consolidation/roadmap.md`](https://github.com/SpartanLaboratories/KotlinBottools/blob/docs/issue-1-bottools-consolidation/docs/plans/1-bottools-consolidation/roadmap.md)
  (§5 is MagicBot's track) and its architecture
  ([`architecture.md`](https://github.com/SpartanLaboratories/KotlinBottools/blob/docs/issue-1-bottools-consolidation/docs/plans/1-bottools-consolidation/architecture.md)
  §7.7).
- MagicBot's own tracking issue is [#1](https://github.com/SpartanLaboratories/MagicBot/issues/1);
  its phases are that issue's sub-issues, and their plans will live under `docs/plans/`.
- MagicBot codes against `bottools` alone. Outbound HTTP reaches it through the library's
  `bottools-http` module; this repository never depends on WebTools directly.

## Design in brief

- **Public bot.** Anyone can invite it. It runs as a new Discord application. Users can delete
  their data with one command, and a privacy policy and terms of service are served from this
  repository's GitHub Pages once Phase 16 lands.
- **Game accounts** are linked globally per Discord user; match posting is a per-server,
  per-member subscription that each member turns on and off.
- **Storage** is SQLite through the library's storage ports, with backups kept for 14 days.
- **Legacy data** from the predecessor bots is imported once, from copies kept outside this
  repository; no legacy data file ever enters it.

## Building

Not yet. Phase 13 adds the Gradle build, which consumes the library through a composite build
beside a `../KotlinBottools` checkout, or through published `bottools` builds otherwise.

## Contributing

Issues and pull requests follow the organisation's
[contributing guide](https://github.com/SpartanLaboratories/.github/blob/main/CONTRIBUTING.md).
Secret scanning and push protection are on; `.gitleaks.toml` adds rules for bot tokens and bare
token files. Never commit a token, a `key.txt`, a `BotData.xml` or any legacy guild data.

## Licence

[Apache-2.0](LICENSE).
