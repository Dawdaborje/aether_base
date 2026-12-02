<p align="center">
  <img src="./assets/base.svg" alt="Aether Base" width="96">
</p>

<h1 align="center">Aether Base</h1>

<p align="center">
  <strong>The shared business foundation every Aether suite builds on: money, places, parties, companies, calendars, numbers and units.</strong><br>
  9 plugins on the Aether platform. Always installed, so no other suite has to reinvent them.
</p>

---

## Why teams choose it

| | |
|---|---|
| **One identity for everyone you deal with** | Customers, suppliers, banks and contacts are all one `party` record with addresses, bank accounts and tags. Duplicates can be merged. |
| **Money that stays consistent** | One base currency and dated exchange rates, so every suite converts the same way. |
| **Numbers without gaps** | Document numbers with prefixes, per-period counters and an optional gapless audit. |
| **Working days that are right** | Holiday calendars and weekly days off, assigned over time to companies, branches and people. |
| **Units that convert** | Units grouped by what they measure, with a factor to a reference unit and per-unit rounding. |
| **Modular** | Each plugin has its own data and design doc. Domain suites (CRM, ERP, HRMS, accounting) link to these instead of keeping their own catalogs. |

## What it covers

**Money and places**
Currencies with a single base and dated FX rates. ISO 3166-1 countries with phone prefixes, usual currencies and regions.

**People and organisations**
Parties as the shared identity for people and organisations: contacts, addresses, banks, tags and duplicate merge. Companies are legal entities that wrap a party and add currency and fiscal year, with one default. A party may optionally link to a login user.

**Time and numbering**
Holiday calendars, weekends, dated assignments and working-day math. Document number sequences with prefixes, resets and a gap audit.

**Units and look**
Units of measure grouped by dimension with conversion. Shared page components (form bar, empty state, link fields) and a calm neutral theme.

Login accounts and access rights stay in the kernel. This workspace owns only the business primitives.

## The plugins (9)

| Plugin | What it does | Depends on | Design |
|---|---|---|---|
| [`base_ui`](./base_ui) | Shared page components for lists, forms, link fields and related panels | none | [design](./base_ui/docs/design.md) |
| [`currency`](./currency) | Currencies and exchange rates against one base | `base_ui` | [design](./currency/docs/design.md) |
| [`country`](./country) | Countries, phone prefixes, usual currencies and regions | `currency`, `base_ui` | [design](./country/docs/design.md) |
| [`party`](./party) | People and organisations: contacts, addresses, banks, tags, duplicates | `currency`, `country`, `base_ui` | [design](./party/docs/design.md) |
| [`company`](./company) | Legal entities: party link, currency, fiscal year, default | `party`, `currency`, `base_ui` | [design](./company/docs/design.md) |
| [`calendar`](./calendar) | Holiday calendars, weekends, assignments, working days | `country`, `company`, `base_ui` | [design](./calendar/docs/design.md) |
| [`number_sequence`](./number_sequence) | Document numbers with prefixes, resets, gapless audit | `base_ui` | [design](./number_sequence/docs/design.md) |
| [`uom`](./uom) | Units by measure group, factor to reference, conversion | `base_ui` | [design](./uom/docs/design.md) |
| [`theme_neutral`](./theme_neutral) | A calm neutral look: soft surfaces, one restrained indigo | n/a | n/a |

## Relation to CRM, ERP and HRMS

These plugins are foundation only. Domain workspaces (CRM pipelines, accounting, leave and payroll, inventory) depend on them and must not duplicate those catalogs.

## Getting started

Plugins that link to another plugin's model must load after it, because `--sync-models` needs the target already in the catalog.

```text
base_ui → currency → country → party → company → calendar
number_sequence and uom: any time after base_ui
```

Example from the Aether repository:

```sh
B=../plugins/base
aether --load-plugin $B/base_ui
aether --load-plugin $B/currency
aether --sync-models $B/country  && aether --load-plugin $B/country
aether --sync-models $B/party    && aether --load-plugin $B/party
aether --sync-models $B/company  && aether --load-plugin $B/company
aether --sync-models $B/calendar && aether --load-plugin $B/calendar
aether --load-plugin $B/number_sequence
aether --load-plugin $B/uom

aether --install-plugin company --org acme   # pulls currency, country, party first
aether --command currency.seed --org acme
aether --command country.seed  --org acme
aether --command uom.seed      --org acme
```

The members of the workspace are declared in [`workspace.toml`](./workspace.toml).

## Documentation

- **Design:** each plugin keeps its design next to its code, in `<plugin>/docs/design.md`.
- **Changes:** see [`CHANGELOG.md`](./CHANGELOG.md).

## Status

Version 0.2.0. Licensed under the Business Source License 1.1, see [`LICENSE`](./LICENSE).
