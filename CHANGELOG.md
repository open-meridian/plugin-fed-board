# Changelog

## 1.4.0

SDK 0.38.0, contract 31: runs on a core of contract 31, which refuses older plugins.

## 1.3.1

SDK 0.37.0: waits for a lost sidecar; its storage is read once registered,
on an instance run as shards or with a standby pod the shard's own folder.

SDK 0.37.1: a raw record kept from two threads at once waits instead of being dropped.

The zero curve's file is read a line at a time and each response kept a piece at a time: their memory no longer grows with the file.

H.15's file and the zero curve's are kept as received beside their records and read from there, beside the event loop: a file answered 304 since it was pushed is not read, and a restart's push or a want no longer holds either file in memory.

## 1.3.0

On open-meridian 0.36.0, contract 30, on core aae501d's harness (contract v30,
chart 0.1.538).

- **The Board's terms in words** (ruling 1032): `licence_default` is gone
  from the contract. `meridian plugin migrate --to 0.36.0` wrote the shared
  licence as words ("Kept by the lake; derived use not restricted; display
  allowed."), which said what the lake did; each dataset now describes the
  Board's terms (`declared.H10_TERMS`, `H15_TERMS`, `ZERO_TERMS`): free, no
  key; public domain, copied and distributed without permission, the Board
  cited as the source; H.10's certified noon buying rates, H.15's series
  reprinted from the New York Fed and the Treasury, the zero curve a staff
  research product revised without notice. The Datasets page draws each
  dataset's own words in place of its fixed "kept; public domain" and "kept;
  US government work". The plugin declares no licence: until a deployment
  admin sets one on Data sources, the lake keeps the rows and reads every
  use right restrictively.
- **How a gap is recovered** (W10.14): all three `backfill` -- the Board's
  files hold every past day. No sessions calendar, no `most_shards`.
- **Pins**: open-meridian 0.36.0 and its base by digest; meridian 0.1.60 in
  the check workflow; core's runtime and harness at `aae501d`, by digest.

## 1.2.0

On open-meridian 0.35.2, contract v29 (rulings 1001 to 1005 and 1009 to 1023:
each role one class), on core v29's harness.

- **Each role one class:** `__main__`'s `Lake` is the data role's class
  (`meridian.roles.data.Role`): H.10's work (`Feed`) and the rates'
  (`Rates`) beside each other, each making its acts through it (their
  `role`, which was the connection), and the SDK's `Wants`, `rates.Feed` and
  `Latency` given it (ruling 1023). It hears each want and hands it to the
  dataset's work, and is registered with `meridian.run`, which delivers the
  settings to `on_settings` before anything is heard, serves the pages and
  sets the figures; its hourly read, H.10's backfill, tending, the licences'
  read and the feed delay's report are its `run`, started again after a
  backoff should it fail. The hand-wired tasks, the `receive` closures and
  signal handling are gone.
- **The settings, typed:** `on_settings` receives the declared class, whose
  `.values` (open-meridian 0.35.2) holds the storage kind's window settings
  beside its fields, read as before.
- **The suite's v29 cases:** a derived series and a pool's factor not
  presented, with why; its wants heard through `Lake` on the recorder.
- **Tests and preview:** the role class bound to the suite's `Recorder`
  (`recorder.bind`), what it hears handed by `recorder.hear`.
- **e2e:** the reader a role class run with `meridian.run_async`.
- **The pins:** open-meridian 0.35.2 and plugin-python:0.35.2 by tag and
  digest (`meridian plugin migrate --to 0.35.1`, then `--to 0.35.2`); core v29's runtime and
  harness at `1ae36f0` (chart 0.1.339) by digest; `meridian` 0.1.57 in
  check.yaml (was 0.1.52).

## 1.1.1

SDK 0.33.4: raw-record writes and enum conversion fixes (ruling 937).

- **The pins:** open-meridian 0.33.1 to 0.33.4, and plugin-python:0.33.4 by
  tag and digest (`meridian plugin migrate --to 0.33.4`: only the pins move),
  and the pin README.md states beside them.

## 1.1.0

On open-meridian 0.33.1, contract v28 (plugin-common-v28), on core v28's
harness.

- **The feed delay, reported** (ruling 518, required again from contract
  v28): each H.15 and zero-curve rate recorded unasked or for a standing
  want has its age at the edge recorded from its published time
  (`roles.Latency` on the SDK's `Wants`), reported every 10 seconds
  (`ReportLatency`); `reports-its-feed-delay` is presented on H.15's file.
- **The suite's v28 cases** (ruling 602): option chains, filings, holdings,
  corporate actions and ratings not presented, kinds the Board never
  publishes; the quality cases, about quotes, too.
- **Connection's own tab row** ("Connection", "Sources") names its
  template values `view` and `views`: the SDK's data template draws its own
  section row from `tabs` from 0.32.3, which drew an empty page in place of
  the sections.
- **`meridian plugin migrate`** (to_0_33_0, to_0_33_1): the SubjectRefs in
  e2e/reader.py and convert.py are `meridian.SubjectRef` (ruling 599).
- **The pins:** open-meridian 0.33.1 and plugin-python:0.33.1 by tag and
  digest; core v28's runtime and harness at `8def82a` (chart 0.1.313) by
  digest; `meridian` 0.1.52 in check.yaml (was 0.1.51).

## 1.0.0

`plugin-fed-h10` renamed `plugin-fed-board`, titled "Federal Reserve Board",
with H.15 and the Board's zero curve joining H.10 (rulings 344, 348, 349 and
504; meridian-design spec/a-public-rates-and-filings-data-plugin). A new
listing and namespace, `fed-board`, so a new major version: a deployment
installs it beside `fed-h10` and moves to it (docs/setup.md).

- **The rename.** The package and plugin `fed-board` (module `fed_board`),
  the title "Federal Reserve Board", the repository open-meridian/plugin-fed-board
  (GitHub redirects the old address), and the README, docs, CI, links and
  pre-push hook with them.
- **H.10 moves unchanged** as the `daily` dataset, now `<instance>:daily` of
  the new instance: the same prices, row keys and catalogue entry. **On the
  first run it is backfilled**, each past week's release read back to the
  ten years it declares, one request every two seconds, its progress noted
  in storage (`backfill-daily.json`) so a restart carries on and a finished
  backfill never runs again.
- **`fed_h15`**, H.15's selected interest rates (ruling 539): read from the
  release's SDMX file (`/releases/h15/data/FRB_h15_xml.zip`, the Data
  Download Program's format; its query builder is removed the week of 9
  November 2026), recorded through `meridian.roles.data.rates`, every
  business-daily series in force against a record the platform seeds: the
  federal funds effective rate against `nyfed: EFFR`, a fixing, actual/360;
  the Treasury constant maturities against Treasury's par and par real yield
  curves, par yields, bond-equivalent, by tenor; and H.15's own six against
  the Board's records (ruling 541) -- the bills' secondary-market rates and
  AA nonfinancial and financial commercial paper, discount rates by tenor;
  the bank prime loan rate and the discount window's primary credit rate,
  fixings, actual/360 simple (H.15 states no convention for primary credit,
  read as the money-market convention of a Fed-set overnight rate, like the
  federal funds rate); the inflation-indexed long-term average, an average,
  bond-equivalent. Every rate carries a convention, which the lake requires,
  and a test holds every recorded rate to it. H.15 states
  no FOMC target range; FRED supplies it (ruling 540).
- **`fed_zero`**, the Board's zero curve (`frb: feds200628`): zero-coupon
  yields, continuously compounded, 1 to 30 years, from
  `/data/yield-curve-tables/feds200628.csv`.
- **Each file read only when changed** (`If-Modified-Since`), its last month
  pushed again so a revision is the row's next version, each rate naming the
  file it was first read from (`firsts-<dataset>.json`); past days pulled on
  a want. Raw responses kept from day one, a file as base64.
- **The pages:** Connection gains a Sources tab, one line per source;
  Datasets is in tabs -- Served, Currencies, Records, Lag -- with the Board's
  citation. Both tools answer every tab.
- **Terms:** each dataset US government work, kept, derived use
  `not_restricted`, displayed; the Board cited on the Datasets page and in
  docs/terms.md. SDK 0.32.2's data-terms fields (`attribution_text` and the
  rest) are not set: core v27 refuses a catalogue carrying them at
  registration, and they come in the next version once core accepts them.
- **The pins:** open-meridian 0.32.2 (contract v27) and plugin-python:0.32.2;
  core v27's runtime and harness at a5da59a (merged as 6d346b3, chart
  0.1.310) by tag and digest; `meridian` 0.1.51 in check.yaml. The SDK's
  0.32.0 migration: the suite's v27 cases mapped -- the rates cases H.15's
  and the zero curve's, those the Board never presents named with why,
  `records-a-datasets-liveness` (it records no liveness: it streams
  nothing) and `queries-the-lake-within-bounds` (now about trades) not
  presented, and `reports-its-feed-delay` not presented, "core receives
  ReportLatency from contract v28, ruling 515" (ruling 518); the e2e
  workflows upload their hidden `.e2e/` logs (`include-hidden-files`).
- **The e2e** reads back H.15 and the zero curve: each record resolved by
  its administrator's code to its `INS-` record and its rows read by
  business date. The harness at a5da59a holds the platform's 22 records
  seeded before ruling 541, so H.15's six own records are asserted reported
  missing there; they resolve on the platform (seeded 2026-10-23), and the
  harness gains them at core's next push.

## 0.6.0

On open-meridian 0.31.0: pins only, no change to what the plugin records
or shows. It speaks contract v26, the SDK's, so the version is a minor one.

- **The pins**: open-meridian 0.31.0, as released on PyPI, and
  plugin-python:0.31.0 by tag in the Dockerfile; core v26's runtime and
  harness (17a13a2, merged as 648e25f, chart 0.1.308) by tag and digest;
  `meridian` 0.1.48 in check.yaml.
- **The data suite's v26 cases.** `queries-the-lake-within-bounds` is
  mapped in `tests/test_suite.py` as the SDK's data template maps it (one
  bounded query of prices, `lake_query`); the plugin itself asks the lake
  nothing. `hears-and-reads-an-event-group` is the SDK's; the outcome
  cases stay not presented.
- The README's, AGENTS.md's and the workflows' words about the pins
  brought up to date.

## 0.5.0 (2026-10-19)
