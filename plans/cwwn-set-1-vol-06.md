# Plan: CWWN (1.06) - The Christian (4)

- **Status:** complete
- **Source type:** cwwn
- **Target folder:** `results/cwwn-set-1-vol-06`
- **Index URL:** https://bibleread.online/all-books-by-Watchman-Nee-and-Witness-Lee/book-collected-works-of-watchman-nee-the-set-1-vol-06-the-christian-4-Watchman-Nee-read-online/
- **Collection name:** `CWWN (1.06) - The Christian (4)`
- **Upload batch size:** 20
- **CLI options:** `--titles page --no-prompt --cache output/cache/cwwn-set-1-vol-06`

## Decisions

| Topic | Decision |
|---|---|
| Source action | `scrape` completed (23 built, 0 skipped, 0 failed, 0 without body) |
| Collection name | `CWWN (1.06) - The Christian (4)` (Amazon MYCD normalizes parentheses to small parens: `CWWN ﹙1.06﹚ - The Christian ﹙4﹚`) |
| Duplicate check | Not previously in `kindle-library-inventory.md` (0 / 23 uploaded). `CWWN (1.02)`'s `003-The-Messenger-of-the-Cross` was left untouched; only Vol. 6's `013-The-messenger-of-the-cross` was added. |
| Special notes | User chose **Option B**: run `webtoepub` unmodified, so page 1 is `001-Gospel-messages.epub` and page 10 is `010-Spiritual-teachings.epub`. |

## Manifest & Progress

| # | File | Kindle Title | EPUB | Upload | Collection | Notes |
|---|---|---|---|---|---|---|
| 001 | `001-Gospel-messages.epub` | 001-Gospel-messages | done | done | done | Gospel messages • msg.1 (*Peace with God*) |
| 002 | `002-Can-morality-save-us.epub` | 002-Can-morality-save-us | done | done | done | Gospel messages • msg.2 |
| 003 | `003-The-suffering-of-the-cross.epub` | 003-The-suffering-of-the-cross | done | done | done | Gospel messages • msg.3 |
| 004 | `004-The-lamb-of-the-Passover.epub` | 004-The-lamb-of-the-Passover | done | done | done | Gospel messages • msg.4 |
| 005 | `005-Why-good-men-go-to-hell.epub` | 005-Why-good-men-go-to-hell | done | done | done | Gospel messages • msg.5 |
| 006 | `006-The-robber-saved.epub` | 006-The-robber-saved | done | done | done | Gospel messages • msg.6 |
| 007 | `007-The-paths-to-hell-1.epub` | 007-The-paths-to-hell-1 | done | done | done | Gospel messages • msg.7 (verified in MYCD) |
| 008 | `008-The-paths-to-hell-2.epub` | 008-The-paths-to-hell-2 | done | done | done | Gospel messages • msg.8 (verified in MYCD) |
| 009 | `009-The-paths-to-hell-3.epub` | 009-The-paths-to-hell-3 | done | done | done | Gospel messages • msg.9 |
| 010 | `010-Spiritual-teachings.epub` | 010-Spiritual-teachings | done | done | done | Spiritual teachings • msg.1 (*Assurance of salvation*) |
| 011 | `011-The-time-of-the-cross-the-timelessness-of-the-cross.epub` | 011-The-time-of-the-cross-the-timelessness-of-the-cross | done | done | done | Spiritual teachings • msg.2 |
| 012 | `012-The-two-natures-a-talk-with-young-believers.epub` | 012-The-two-natures-a-talk-with-young-believers | done | done | done | Spiritual teachings • msg.3 |
| 013 | `013-The-messenger-of-the-cross.epub` | 013-The-messenger-of-the-cross | done | done | done | Spiritual teachings • msg.4 (distinct from CWWN 1.02 `003-The-Messenger-of-the-Cross`) |
| 014 | `014-Honesty-deception-and-spiritual-knowledge.epub` | 014-Honesty-deception-and-spiritual-knowledge | done | done | done | Spiritual teachings • msg.5 |
| 015 | `015-Calmness-of-mind.epub` | 015-Calmness-of-mind | done | done | done | Spiritual teachings • msg.6 |
| 016 | `016-Borrowed-spiritual-experience.epub` | 016-Borrowed-spiritual-experience | done | done | done | Spiritual teachings • msg.7 |
| 017 | `017-How-to-be-without-want.epub` | 017-How-to-be-without-want | done | done | done | Spiritual teachings • msg.8 |
| 018 | `018-The-source-of-faith.epub` | 018-The-source-of-faith | done | done | done | Spiritual teachings • msg.9 |
| 019 | `019-Faith-in-practice.epub` | 019-Faith-in-practice | done | done | done | Spiritual teachings • msg.10 |
| 020 | `020-Essentials-and-nonessentials.epub` | 020-Essentials-and-nonessentials | done | done | done | Spiritual teachings • msg.11 |
| 021 | `021-Talks-on-faith.epub` | 021-Talks-on-faith | done | done | done | Spiritual teachings • msg.12 |
| 022 | `022-Bribing-the-conscience.epub` | 022-Bribing-the-conscience | done | done | done | Spiritual teachings • msg.13 |
| 023 | `023-The-condescension-of-the-Lord-Jesus.epub` | 023-The-condescension-of-the-Lord-Jesus | done | done | done | Spiritual teachings • msg.14 |

Status values: `pending`, `processing`, `done`, `blocked`.

## Unresolved / Follow-ups

- None. All 23 docs (`001–023`, including `007` and `008`) are verified inside `CWWN ﹙1.06﹚ - The Christian ﹙4﹚` on Amazon MYCD (collection URL id `718ad730-8917-44a8-bfd8-8a0fe8424320`).
- Note: Live MYCD reported `475` total docs and `13` collections (18 docs / 3 collections added outside this plan since the 2026-11-24 inventory snapshot, matching CWWN Vol. 3–5). Refresh `kindle-library-inventory.md` / `kindle-current.*` if you want those tracked too.

## Handoff Notes

- **EPUBs ready:** `23 / 23`
- **Uploaded:** `23 / 23`
- **In collection:** `23 / 23`
- **Next action:** Complete. Ready to commit.
