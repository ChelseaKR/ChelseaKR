# State of the portfolio

*Measured 2027-01-01. Every figure on this page was taken from a live query or a repository
on that date, and the command that produces it is named so you can re-take it.*

There are a lot of repositories on this profile and most of them are pre-1.0. This page is the
honest map: what you can actually install, what is actually running, what is archived, what is a
demonstration, and what is stuck waiting on a person rather than on code.

## Reach

```text
48 public repositories of my own, plus 12 forks
16 of the 48 are archived
49 stars across all of them
```

`gh repo list ChelseaKR --limit 200 --json name,visibility,isFork,isArchived,stargazerCount`.

Those counts move, which is why every figure here carries a date and the command that reproduces
it. The last version of this page, from 2026-09-18, counted 47 repositories.

Nobody depends on this work. There is no user base, no download count worth quoting, and no
adoption story. If a number on this profile ever suggests otherwise, it is wrong and I would
like to know.

## Installable

Ten of these are published on PyPI under my name:

| Package | Version on PyPI | `pip install` |
|---|---|---|
| [`gtfs-scorecard`](https://github.com/ChelseaKR/gtfs-scorecard) | 1.6.1 | `gtfs-scorecard` |
| [`ctdl-validate`](https://github.com/ChelseaKR/ctdl-validate) | 0.2.1 | `ctdl-validate` |
| [`tods-validate`](https://github.com/ChelseaKR/tods-validate) | 0.11.0 | `tods-validate` |
| [`oscal-validate`](https://github.com/ChelseaKR/oscal-validate) | 0.5.0 | `oscal-validate` |
| [`fhir-scorecard`](https://github.com/ChelseaKR/fhir-scorecard) | 0.3.0 | `fhir-scorecard` |
| [`habitable`](https://github.com/ChelseaKR/habitable) | 0.4.0 | `habitable` |
| [`gauntlet`](https://github.com/ChelseaKR/gauntlet) | 0.3.0 | `gauntlet-evals` |
| [`outcome-receipts`](https://github.com/ChelseaKR/outcome-receipts) | 0.2.2 | `outcome-receipts` |
| [`nearmiss`](https://github.com/ChelseaKR/nearmiss), archived | 0.4.0 | `nearmiss-safety` |
| [`cairn`](https://github.com/ChelseaKR/cairn), archived | 0.3.0 | `cairn-assistant` |

Eight of the ten match the version their repository declares. The exceptions are
`gtfs-scorecard`, where the main branch says 1.7.0, and `outcome-receipts`, where it says 0.3.0.
Neither version has been released, so `pip install` gives you the older one
shown here. The two archived packages still install.

`afterward` releases data rather than a package: five date-tagged dataset releases so far,
`dataset-2026-08-04` through `dataset-2026-09-18`. Read a repository's own releases page rather
than inferring from the absence of a `vX.Y.Z` tag.

## Live

Thirty of the forty-eight repositories declare a homepage, and on 2027-01-01 every one of the
thirty answered `200` to a logged-out request. Answering is not the same as being current. These
are the active projects where the site *is* the thing:

- [gtfsscorecard.org](https://gtfsscorecard.org): daily GTFS scorecards
- [afterward.chelseakr.com](https://afterward.chelseakr.com/en/): California training programs
- [homeroom.chelseakr.com](https://homeroom.chelseakr.com): California school pages
- [chelseakr.github.io/fhir-scorecard/](https://chelseakr.github.io/fhir-scorecard/): public FHIR
  endpoint grades
- [familygreenhouse.net](https://familygreenhouse.net): household plant care
- [nexthomegame.com](https://nexthomegame.com): calendar feeds for women's pro and college sports
- [trouttruck.com](https://trouttruck.com): California's trout planting schedule, plus other
  states. California is current; two of the other states are past the freshness limit I set for
  them
- [lakenotice.com](https://lakenotice.com): toxic algae advisories in California and Missouri
- [tidehours.com](https://tidehours.com): tide predictions for US stations
- [queerframe.app](https://queerframe.app): the site for an iPhone guide to queer TV
- [chelseakr.github.io/ctdl-validate/](https://chelseakr.github.io/ctdl-validate/) and
  [chelseakr.github.io/tods-validate/](https://chelseakr.github.io/tods-validate/): browser
  playgrounds for the two validators
- [chelseakr.github.io/perimeter/](https://chelseakr.github.io/perimeter/): wildfire dataset
  coverage

Ten more active repositories point at documentation, a demo or published evidence:
`ca-tariff-parse`, `chalkline`, `fare-policy-assistant`, `gauntlet`,
`gtfs-scorecard-action-smoke`, `habitable`, `outcome-receipts`, `permit-bearings`, `sprout` and
`trans-docs-navigator`. The other seven homepages belong to archived projects.

## Archived

Sixteen repositories are archived: readable, but no longer maintained. Their sites and packages
may still answer, and nothing behind them is being updated.

- **Evaluation and receipts:** `cairn`, `exitdrill`, `obligation-receipts`, `plumbline`
- **California filings and records:** `ceqa-preflight`, `power-content-check`,
  `transit-delivery-atlas`, `wildfire-service-territory-overlap`
- **Health, education and credentials:** `ctdl-validate-jvm`, `disclosed`, `mrf-honest`
- **Community and personal:** `davis-bike-hazard-map`, `lavender-rotation`, `ledger`, `nearmiss`,
  `swelter`

## Real data, and not

Some of these run against data a public body actually published. Others run against fixtures I
wrote, and the ones that do say so in their own README rather than leaving you to find out:

- [`exitdrill`](https://github.com/ChelseaKR/exitdrill), archived — *"synthetic
  data only"*, in the status line of its README
- [`obligation-receipts`](https://github.com/ChelseaKR/obligation-receipts), archived —
  *"offline CLI and synthetic demonstration"*
- [`habitable`](https://github.com/ChelseaKR/habitable) — real tool, and its
  [live demo](https://habitable.chelseakr.com/) runs on synthetic data; its README's own status
  line lists *"No independent security/legal review, real tenant-union pilot"* among what is
  still missing
- [`nearmiss`](https://github.com/ChelseaKR/nearmiss), archived — the committed city datasets are
  synthetic; the 2020–2024 NHTSA FARS reference surface is real
- [`swelter`](https://github.com/ChelseaKR/swelter), archived — the live map is
  atmospheric model output, not physical sensors

Do not read a synthetic demonstration as a deployment. Where a project is running on real
published files, its README says which files and when they were acquired, and several publish
their own coverage as an output rather than a footnote.

## Blocked on a person, not on code

This is the part of the map I would most want to read about somebody else's portfolio, and it
is the part that never gets written down.

**Every record in the document navigator is past its recheck date.**
[`trans-docs-navigator`](https://github.com/ChelseaKR/trans-docs-navigator) holds 688 records
across [53 jurisdiction files](https://github.com/ChelseaKR/trans-docs-navigator/tree/main/corpus/jurisdictions),
each with a `last_verified` date and a recheck limit of 30 days (240 records) or 90 (448).
Adding those together against the real clock:

```text
records                          688
past their recheck date          688
last record expired              2026-12-04
marked "verified" in the data    530
checked by a named person        0
sole verifier on record          "Pilot Seed Reviewer", a placeholder
```

In September this page said that would happen on December 4, and it did. The site's guide pages
tell readers that the records need reverification. The data is less careful: 530 records still
carry the word "verified", and
[issue 251](https://github.com/ChelseaKR/trans-docs-navigator/issues/251) is open to fix that.
No code can supply the missing part, which is a named person checking each state's records against
the official source.

**The GTFS remediation handoff has no pilot participant.** Its recheck step is badged *Pilot*
on [gtfsscorecard.org](https://gtfsscorecard.org) for that reason, the
[call for a participant](https://github.com/ChelseaKR/gtfs-scorecard/issues/185) is still open,
and it stays badged that way until an agency, vendor or support program actually walks through
it.

**No Spanish answer in the fare assistant has been rated by a qualified speaker.**
[`fare-policy-assistant`](https://github.com/ChelseaKR/fare-policy-assistant) ships a
bilingual corpus and a 385-case evaluation harness. Its own README says 0 of its 28 Spanish
answers are rated, and that the bilingual-parity gate has been failing on the full suite since
2026-08-22 ([issue 165](https://github.com/ChelseaKR/fare-policy-assistant/issues/165)). The
rider assistant itself is offline, and the repository is in maintenance.
Spanish review is the open gate across several projects here, including my own site.

**The community-run systems never found a community to run them.**
[`ledger`](https://github.com/ChelseaKR/ledger), a preservation system, and
[`swelter`](https://github.com/ChelseaKR/swelter), for heat and air quality, were both designed
for a community to run itself. Neither could be finished by writing more code, and both are now
archived.

## What I would not rely on

Every repository here states its own maturity in its first line, and I would rather you took
its word than mine. Read that line before you read anything else. Where a project says
*pre-alpha*, *technical alpha*, *in build*, *shelved*, or *not currently live*, it means it.

The three things I would be most careful about: nothing here has had an independent security
review; the Spanish content across the portfolio has not been reviewed by a qualified native
speaker; and every "grade" this portfolio publishes about a named organization is computed
from that organization's own published files, which is a narrow claim and is written to stay
narrow.

## How to check this page

```sh
# reach
gh repo list ChelseaKR --limit 200 --json name,visibility,isFork,isArchived,stargazerCount

# published version of any package above
curl -s https://pypi.org/pypi/outcome-receipts/json | python3 -c 'import json,sys; print(json.load(sys.stdin)["info"]["version"])'

# every declared homepage, and whether it answers
gh repo list ChelseaKR --limit 200 --json name,visibility,isFork,homepageUrl \
  | python3 -c 'import json,sys; [print(r["name"], r["homepageUrl"]) for r in json.load(sys.stdin) if r["visibility"]=="PUBLIC" and not r["isFork"] and r["homepageUrl"]]' \
  | while read -r name url; do printf "%s %s %s\n" "$(curl -s -o /dev/null -w '%{http_code}' -L "$url")" "$name" "$url"; done

# the corpus expiry, from the committed files
git clone --depth 1 https://github.com/ChelseaKR/trans-docs-navigator
# then sum last_verified + recheck_sla_days over corpus/jurisdictions/*.json
```

If any of it has drifted, that is a defect in this page and I would like an issue about it.

---

*This page is CC BY 4.0, like the rest of this repository's prose.*
