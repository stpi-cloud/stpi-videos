# STPi Social Video Asset Repository (`stpi-cloud/stpi-videos`)

## 2026-12-05 — re-rendered, and the old rotation is superseded

The 30 shorts + 1 long film in `shorts/` and `long/` were encoded when the copy said **76 board
families / 76 endpoints**. The copy moved to **80 board families, 121 endpoints, 21 markets** on
2026-11-24 and those frames were never re-encoded, because the thing that made them was gone.

The renderer now exists and is checked in (`video-pipelines/`, one copy per venture, with
`tools/check-facts.py` refusing any script whose numbers are not in that venture's facts). Eight
fresh promos were rendered from those checked-in scripts on 2026-12-05 and are here:

| File | Venture | Length | Size | On screen |
| :--- | :--- | :--- | :--- | :--- |
| `renders-2026-12-05/stpi-promo-01.mp4` | STPi | 14s | 1.43 MB | 80 verified board families · 121 endpoints · 21 African markets |
| `renders-2026-12-05/bidfold-promo-01.mp4` | Bidfold | 14s | 1.33 MB | tender desk, not tender search |
| `renders-2026-12-05/coldread-promo-01.mp4` | Coldread | 14s | 1.35 MB | mechanism audit |
| `renders-2026-12-05/kiln-promo-01.mp4` | KiLN | 14s | 1.41 MB | one system of record for a hub |
| `renders-2026-12-05/openpractice-promo-01.mp4` | Open Practice | 14s | 1.19 MB | practical AI learning |
| `renders-2026-12-05/proofhand-promo-01.mp4` | Proofhand | 14s | 1.39 MB | checks visitors never see |
| `renders-2026-12-05/tapstall-promo-01.mp4` | Tapstall | 14s | 1.21 MB | a shop link for the markets the big platforms skip |
| `renders-2026-12-05/tightbucket-promo-01.mp4` | TightBucket | 14s | 1.47 MB | free website leak audit |

**Do not post anything from `shorts/` or `long/`.** Those files are kept only so the record of
what was published is not lost. Deleting them is an owner decision, not a maintenance task.

The lane that posted them was Buffer Account C, which no longer posts video (D-68). Native upload
lanes are `ops/youtube.py` and `ops/yt_studio.py` in `stpi-cloud/stpi`.

---

# Original README below (numbers now stale)

Dedicated public video repository powering **Buffer Account C** (`YouTube`, `TikTok`, `Google Business Profile`) across the STPi Company Account and all Seller Accounts (`Seller A`, `Seller B`, ...).

## Full 30-Day Monthly Video Rotation (30 Short Promos + 1 Long Flagship = 31 Videos)

| Day | File | Duration | Size | Headline |
| :--- | :--- | :--- | :--- | :--- |
| Day 01 | `shorts/STPi-Promo-Short-01.mp4` | 51s | 499 KB | **#01: Stop Spending 4 Hours Every Night Rewriting CVs & Hunting Boards** |
| Day 02 | `shorts/STPi-Promo-Short-02.mp4` | 54s | 507 KB | **#02: Every Regional Job Board Global Sites Miss — Checked Daily** |
| Day 03 | `shorts/STPi-Promo-Short-03.mp4` | 47s | 459 KB | **#03: Turn Your CV Into an Executive Multi-Page Publication in 1 Click** |
| Day 04 | `shorts/STPi-Promo-Short-04.mp4` | 44s | 461 KB | **#04: Zero Spam Bots: You Approve Every Pack & Send From Your Own Email** |
| Day 05 | `shorts/STPi-Promo-Short-05.mp4` | 42s | 450 KB | **#05: Too Busy to Job Hunt? Let Our Specialists Run STPi For You** |
| Day 06 | `shorts/STPi-Promo-Short-06.mp4` | 38s | 349 KB | **#06: Scale Your Recruitment Desk or Coaching Practice Without Extra Staff** |
| Day 07 | `shorts/STPi-Promo-Short-07.mp4` | 25s | 255 KB | **#07: Own the Entire Placement Engine on Your Own Servers with Docker** |
| Day 08 | `shorts/STPi-Promo-Short-08.mp4` | 21s | 227 KB | **#08: Try STPi Free Today: 7-Day Cloud Trial or Free Forever Laptop Demo** |
| Day 09 | `shorts/STPi-Promo-Short-09.mp4` | 28s | 293 KB | **#09: Yellow Speech Bubbles & Arrows Point to Every Single Button You Click** |
| Day 10 | `shorts/STPi-Promo-Short-10.mp4` | 33s | 310 KB | **#10: Real Humans Ready to Help on WhatsApp, Email & All Social Channels** |
| Day 11 | `shorts/STPi-Promo-Short-11.mp4` | 32s | 301.3 KB | **Every Free African Job Board Scanned Daily On Autopilot** |
| Day 12 | `shorts/STPi-Promo-Short-12.mp4` | 32s | 284.1 KB | **Select 9, 12, or All 16 Served African Countries in One Click** |
| Day 13 | `shorts/STPi-Promo-Short-13.mp4` | 26s | 275.8 KB | **Found a Job on WhatsApp or LinkedIn? Let STPi Build & Send the Pack** |
| Day 14 | `shorts/STPi-Promo-Short-14.mp4` | 27s | 279.6 KB | **All 12 Executive A4 CV Designs + ATS Audit Kit for Just $19 (R350)** |
| Day 15 | `shorts/STPi-Promo-Short-15.mp4` | 25s | 245.1 KB | **Why Generic CVs Get Rejected — And How STPi Tailors Every Send** |
| Day 16 | `shorts/STPi-Promo-Short-16.mp4` | 24s | 241.2 KB | **Never Lose an African NGO or Corporate Role Over Missing Certificates** |
| Day 17 | `shorts/STPi-Promo-Short-17.mp4` | 23s | 231.9 KB | **Custom Brand Hex Colours, Light/Dark Headers & Headshot Slots** |
| Day 18 | `shorts/STPi-Promo-Short-18.mp4` | 26s | 247.4 KB | **Kenya, Uganda, Tanzania, Rwanda & Burundi — Hunted Daily (Mon–Sat)** |
| Day 19 | `shorts/STPi-Promo-Short-19.mp4` | 32s | 289.2 KB | **ZA, ZW, ZM, Barotseland, BW, NA, MW, LS & SZ — Complete Local Coverage** |
| Day 20 | `shorts/STPi-Promo-Short-20.mp4` | 28s | 262.5 KB | **Kinshasa, Lubumbashi, Goma & Luanda Vacancies — Hunted Automatically** |
| Day 21 | `shorts/STPi-Promo-Short-21.mp4` | 31s | 281.3 KB | **ReliefWeb, Impactpool, UN Duty Stations, Kubatana & Kaleta in One Feed** |
| Day 22 | `shorts/STPi-Promo-Short-22.mp4` | 24s | 237.1 KB | **Earn Global Remote Income Without Wasting Time on Region-Locked Ads** |
| Day 23 | `shorts/STPi-Promo-Short-23.mp4` | 25s | 237.5 KB | **Onboard Agency Candidates in 2 Minutes With Single-Use Intake Links** |
| Day 24 | `shorts/STPi-Promo-Short-24.mp4` | 25s | 244.6 KB | **Why Sending From Your Own Mailbox Beats 'Easy Apply' Portals** |
| Day 25 | `shorts/STPi-Promo-Short-25.mp4` | 25s | 245.9 KB | **Automatic Alerts the Moment an Employer Replies to Your Application** |
| Day 26 | `shorts/STPi-Promo-Short-26.mp4` | 24s | 251.4 KB | **Earn 30% Commission on Every STPi Plan You Refer via Whop** |
| Day 27 | `shorts/STPi-Promo-Short-27.mp4` | 26s | 267.0 KB | **Run a 15-Candidate, 1,000-Send/Month Recruitment Studio on Autopilot** |
| Day 28 | `shorts/STPi-Promo-Short-28.mp4` | 26s | 249.1 KB | **Tailored to Every Role — Yet 100% Faithful to Your Real Career History** |
| Day 29 | `shorts/STPi-Promo-Short-29.mp4` | 29s | 279.1 KB | **Crystal-Clear Commercial Terms + 'For Dummies' Guides in 4 Formats** |
| Day 30 | `shorts/STPi-Promo-Short-30.mp4` | 25s | 267.0 KB | **From Free Trial & $19 Setup to $49/mo DFY & Agency Tiers — Start Today** |
| Flagship | `long/STPi-Promo-Long-Complete.mp4` | 6m 23s | 3812 KB | **STPi Complete Flagship Social Media Promotional Video (Long Form)** |

## Uploading Additional Videos
Drop any `.mp4`, `.mov`, or `.webm` into:
- `shorts/` — rotated across Company & Seller accounts for YouTube Shorts, TikTok, and Google Business Profile
- `long/` — rotated for full-length YouTube uploads
- `company/`, `seller-a/`, `seller-b/` — persona-specific overrides
