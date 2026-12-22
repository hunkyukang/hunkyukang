# Hunkyu Kang

Python automation developer based in Seoul, South Korea (UTC+9).
I turn repetitive Sheets, Excel, and API tasks into logged, tested scripts
you can rerun without me. I also contribute tested bug fixes to open-source
projects, especially bugs that are hard to reproduce outside Korea:
Korean-text handling, timezone boundaries, and Windows compatibility.

What you can hand me:

- Sheets/Excel report automation that used to be done by hand
- API integrations and data cleanup between tools
- Repetitive tasks turned into scripts, with logs and rerun instructions

Core stack: Python · Google Sheets / Excel / CSV · REST APIs · pytest / unittest

How I work: async and spec-driven. We confirm the spec first, I deliver with
tests and logs, and hand over rerun documentation.

## Selected merged contributions

- [esploro-group/bondfoundry #76](https://github.com/esploro-group/bondfoundry/pull/76) and [#78](https://github.com/esploro-group/bondfoundry/pull/78) — tenant-scoping fixes so list/detail endpoints cannot expose another tenant's data, including maintainer-requested follow-ups.
- [lfnovo/open-notebook #1724](https://github.com/lfnovo/open-notebook/pull/1724) (43k★) — match accented/Korean file names across NFC/NFD Unicode normalization forms.
- [byungjunjang/web-crawler #19](https://github.com/byungjunjang/web-crawler/pull/19) (207★) — fixed a hang on Korean Windows user names caused by cp949 decoding.
- [rlaope/oh-my-hermes #3646](https://github.com/rlaope/oh-my-hermes/pull/3646) (6.8k★) — executable regression-witness checker for the verification gate.
- [omarelshamy25x/shamy-tashih #15](https://github.com/omarelshamy25x/shamy-tashih/pull/15) — restored Korean syllable conversion to US keyboard input, verified with a roundtrip test over all 11,172 modern Hangul syllables.
- [CodeWithCJ/SparkyFitness #4208](https://github.com/CodeWithCJ/SparkyFitness/pull/4208) (7.5k★) — fixed weekly coach percent to use average intake vs. target instead of adherence.
- [dsccommunity/SqlServerDsc #2512](https://github.com/dsccommunity/SqlServerDsc/pull/2512) (389★) — SqlWindowsFirewall Ensure Absent handling fix.
- [eddiethedean/formatparse #210](https://github.com/eddiethedean/formatparse/pull/210) — preserve single-digit timezone offsets in global datetimes.

The contributions above include regression tests or follow-up fixes from
maintainer review.

## My own project

- [37-continue](https://github.com/hunkyukang/37-continue) — pick up an AI coding session where it left off, even after it is cut off. Local-first checkpoints and handoffs, Python 3.10+, ~95 unit tests, MIT.
