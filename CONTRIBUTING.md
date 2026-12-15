# Contributing to GetTechAPI

This guide applies to every repository in the organisation. Each repository's
README has its own layout and commands; read it before you start.

## Pick the repository

| You want to change | Repository |
| --- | --- |
| A hardware, software or website record, or the public site | [TechAPI](https://github.com/GetTechAPI/TechAPI) |
| The validator, the API, the collectors or the verification tiers | [TechEngine](https://github.com/GetTechAPI/TechEngine) |
| A video game record | [game-catalog](https://github.com/GetTechAPI/game-catalog) |
| An engineering-sample CPU record | [cpu-engineering-samples](https://github.com/GetTechAPI/cpu-engineering-samples) |
| The repository health check or the satellite scaffolder | [TechMachine](https://github.com/GetTechAPI/TechMachine) |
| The organisation profile or these shared files | [.github](https://github.com/GetTechAPI/.github) |
| The organisation homepage at gettechapi.github.io | [GetTechAPI.github.io](https://github.com/GetTechAPI/GetTechAPI.github.io) |

Not sure a record is wrong? Open an issue first with
[TechAPI's issue forms](https://github.com/GetTechAPI/TechAPI/issues/new/choose).
Questions go to [TechAPI's Discussions](https://github.com/GetTechAPI/TechAPI/discussions);
[SUPPORT.md](SUPPORT.md) says where everything else goes.

## Branches

- TechAPI, TechMachine, game-catalog and cpu-engineering-samples: `develop` is
  the default and integration branch. Cut your branch from `develop` and open
  the pull request against `develop`.
- `main` in those repositories is the released state. It moves only through a
  release pull request from `develop`.
- TechEngine, `.github` and GetTechAPI.github.io work on `main`: branch from it
  and target it.
- Name work branches `feat/*`, `data/*`, `fix/*`, `chore/*`, `docs/*` or `ci/*`.

## Titles and commits

Pull request titles and commits follow
[Conventional Commits](https://www.conventionalcommits.org/), for example
`feat(data/cpu): add EPYC Rome SKUs` or `fix(validate): reject empty slugs`.

## Data and sources

- Every data record needs `source_urls` with at least one canonical reference.
- Wikipedia (CC BY-SA) and Wikidata (CC0) data may be used.
- Vendor pages are cited as references, not scraped.
- Images come only from Wikimedia Commons.
- One record is one JSON file. Follow the paths and slug rules in the
  repository's README.

## Before you open the pull request

Run the repository's validator, and its tests where it has them. The validator
must pass. The commands are in each README under "Self-check" (TechEngine:
"Quickstart"; TechMachine: "Health check").

Fill in the pull request template. Keep one topic per pull request.

Maintainer pull requests are opened by hand from the TechEngineBot account,
with the sidebar (assignees, labels, milestone, projects) filled in by hand.
Commits, pushes and merges stay on the maintainer's own account.

## Worked example: fixing one wrong spec

Say the API reports the Core i9-14900K's boost clock as 6.2 GHz, and Intel's
page says 6.0 GHz.

1. Find the file. The record's `slug` is `core-i9-14900k`; in TechAPI it is
   `data/cpu/intel/2023/consumer/core-i9-14900k.json`
   (`git ls-files | grep core-i9-14900k.json` finds it).
2. Branch from `develop`: `git switch -c data/fix-core-i9-14900k-boost develop`.
3. Change the one value, `"boost_clock_ghz": 6.0`, and add the page you read
   it on to `source_urls` if it is not there yet.
4. Run the validator: `python -m app.validate`.
5. Commit with a Conventional Commits title, for example
   `fix(data/cpu): correct the Core i9-14900K boost clock`, push, and open the
   pull request against `develop`. Say where the new value comes from.

If you would rather not edit the file yourself, open a
[data correction](https://github.com/GetTechAPI/TechAPI/issues/new?template=data_correction.yml)
with the same information and the maintainer will make the change.

## Releases and versioning

- Data repositories are released from `main` with a tag named
  `data-YYYY.MM.DD`. TechEngine and TechMachine use semantic version tags
  (`vX.Y.Z`).
- Every tag has a GitHub release written by hand. Its notes have the sections
  Additions, Removals, Corrections and Statistics (empty ones are left out),
  one line per change with its pull request number. Removals list every slug
  that stops existing.
- The `v1` URL shape does not change. A slug is never reused for a different
  thing. Fields can be added at any time; removing a field or changing what it
  means waits for a new major version (`v2`).
- Each repository's `VERSIONING.md` states exactly what it promises.

## Checks

- Every pull request runs the repository's checks with a read-only token.
- For an important pull request a maintainer adds the `final-check` label. A
  full check then runs and the TechEngineBot account posts one comment with the
  verdict. You do not need to ask for it.
- Nothing runs on a schedule, and no workflow opens or approves pull requests.

## Shared files

The issue forms, the label set ([labels.yml](labels.yml)) and the community
files ([CODE_OF_CONDUCT](CODE_OF_CONDUCT.md), [SECURITY](SECURITY.md),
[SUPPORT](SUPPORT.md), [GOVERNANCE](GOVERNANCE.md) and this guide) live in
`.github` and apply to every repository. A repository keeps only its
CODEOWNERS and, where it needs one, its own pull request template.

## Licence

By contributing you agree that data is published under CC BY-SA 4.0 and code
under MIT, as stated in each repository.
