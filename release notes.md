# TickerSec release notes

## 2.8.10
- **Previous versions always offers up to 3 versions back** (Settings → Updates), plus any newer or beta version. The list now loads as soon as Settings opens.
- Versions older than 2.8.8 don't have this list, so they're marked: going back to one of those means reinstalling from GitHub to come forward again.
- A "skipping version X" note left from going back clears itself once a newer version is installed.
- **Release notes in the app:** Settings → Updates shows what's new in the installed version, and each version in Previous versions has a *What's new* button — both from that version's GitHub Release.

## 2.8.9
- **New: Weather alerts** (Settings → Weather alerts) — official National Weather Service alerts for the states you pick (all 50 states, DC, Puerto Rico and the territories), in one ⚠️ Weather Alerts ticker. *Warnings only* (on by default) leaves out watches and advisories.
- **New: Recalls & Safety** — one ticker of official recalls: CPSC products, FDA recalls, FDA MedWatch safety alerts, USDA meat & poultry and NHTSA vehicles.
- **62 more sources, every one tested before it was added:** 14 service status pages (Dropbox, Box, Datadog, Twilio, Stripe, PayPal, Epic Games, Reddit, Notion, DigitalOcean, Vercel, Twitch, Akamai/Linode, Jira & Confluence); 8 vendors in Vendor Security Advisories (Ivanti, SonicWall, Citrix, VMware, Juniper, Atlassian, SAP, Adobe); Microsoft Threat Intelligence, ESET, Rapid7, Proofpoint, Exploit-DB and Google Project Zero in Threat Intelligence; AP, Reuters, USA Today, NBC News, Axios, Politico and The Hill in U.S. News; CDC, FDA, STAT and Medical Xpress in Health; NOAA, Phys.org, New Scientist and Nature in Science & Space; Eurogamer, Kotaku, GamesRadar+ and Steam in Gaming; NFL, NBA, MLB, NHL, college football, college basketball and soccer in Sports; scam warnings in Cybersecurity; and *New from EPOMD Training Labs*.
- Everything new starts off — your tickers don't change until you pick something.

## 2.8.8
- **New: International** (Settings → International) — 164 news sources from 15 world regions, every one tested before it was added: UK & Ireland, Canada, Australia & New Zealand, Western Europe, Nordics, Central & Eastern Europe, Middle East, Africa, South Asia, East Asia, Southeast Asia, Latin America & Caribbean, International Cyber Alerts, International Weather & Disasters and Google News for 49 countries. All off until you choose; tick a whole region or single sources.
- **New: Own ticker for a Local TV station** — click 📌 next to a station in Settings → Local TV to give it a bar of its own; the rest keep scrolling together.
- **New: World Breaking** — one ticker of breaking incidents anywhere in the world from 17 international outlets, newest first.
- The international list (intl.json in this repository) refreshes itself between versions.
- Settings pages now share the same controls: a count, search, **Clear all** (asks first, with Undo — now on News agencies too), **Select all / Clear** for each group (now on Industry tickers too), and **Test selected / Test all / Save results…** on every page.
- **New: Beta channel** — Settings → Updates → Update channel: *Stable* (tested releases) or *Beta* (test versions first, plus every stable release). On a beta, switching back to Stable offers a one-click *Return to stable*.
- **New: Previous versions** — Settings → Updates lists every published version; *Go back* installs an earlier one if an update causes a problem (settings kept, installer checked against its published checksum). TickerSec then won't offer the version you left again until something newer comes out (*Offer it again* undoes that).
- Fixed: combined tickers (industries, Local TV and others) said "Couldn't reach…" when just one of their sources was down; they now show it only when every source fails, and otherwise say how many are unreachable. The "no new headlines" message no longer includes the ticker's description by mistake.

## 2.8.7
- **New: Watchlist** — add the companies you care about (or one-click starter lists: banks, credit bureaus & payments, cloud & SaaS, carriers, airlines, retail, healthcare, crypto exchanges). Any ticker flags a headline that mentions one with a cyan highlight and a 👁 tag, plus an optional alert pop-up. *Only security news* keeps it to breaches, hacks, ransomware, leaks and outages.
- **New: Industry tickers** — eight tickers of cyber incidents by industry (Finance & Crypto, Tech & SaaS, Healthcare & Pharma, Retail & Hospitality, Telecom & Media, Travel & Logistics, Industrial, Energy & Automotive, Education, Government & Nonprofit).
- Both are in Settings → Industries & Watchlist, off until you choose. The industry list (industries.json in this repository) refreshes itself between versions.
- Feeds used by several tickers are now fetched once and shared.

## 2.8.6
- **New: Local TV** — about 400 local TV news stations across the U.S. in Settings → Local TV. Pick a whole state, a TV market (it covers neighbouring states too) or single stations; they scroll in one Local TV ticker, newest first, or one ticker per state. Optional *Breaking only* filter.
- The list opens on the states in your time zone, and *Test all stations* checks every feed (results can be saved as a CSV).
- The station list (local-tv.json in this repository) refreshes itself between versions — new and fixed stations arrive without a new install.

## 2.8.5
- Update test: same as 2.8.4 — confirms automatic updates from this repository work.

## 2.8.4
- **Updates now come straight from this GitHub repository.**
- **New Settings** — a Status page (feed health, quick actions), a Headlines page, and a live preview on Display and Alerts.
- **Fixed: headlines that stop opening** after TickerSec has run for a while.
- The tickers stay full after a self-refresh.

> If TickerSec 2.7.6 – 2.8.2 says it can't check for updates, download **TickerSec-Setup.exe** from this repository once — it updates itself from then on.
