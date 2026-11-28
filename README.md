# Emergency Numbers BD — জরুরি নম্বর বাংলাদেশ

A single-page, offline emergency-numbers directory for Bangladesh. Tap any number to call it.

## What it does

- **39 services / 41 dialable numbers, all verified** and embedded in the page — no server, no fetch, works fully offline on GitHub Pages.
- **999 hero call button** — National Emergency Service (police, fire, ambulance), free, 24/7.
- **Search** across names (English + Bengali), numbers, descriptions and tags.
- **Filter by category** (Emergency, Police, Fire, Health, Hospitals, Utilities, Helplines, Transport) **and by division** — a division shows its local entries plus all national numbers.
- **Favourites** — star any number; favourites persist in `localStorage` and appear in a quick-call strip at the top, with a "Favourites only" filter.
- **One-tap `tel:` links** on every number (including second numbers, e.g. Tourist Police), plus a copy button.
- **EN / বাংলা toggle** for the whole UI.
- **Red/white urgent-but-clean design**, big tappable cards, mobile-first.

## Numbers included

National Emergency 999 · Fire Service 102 · Shasthyo Batayon 16263 · Violence Against Women & Children 109 · Child Helpline 1098 · Govt. Info 333 · Disaster Warning 1090 · Coast Guard 16111 · BIWTA 16113 · Tourist Police 01320-222222 · Anti-Corruption 106 · Legal Aid 16430 · NID 105 · Land 16122 · e-Passport 16445 · Govt. Ambulance 199 · IEDCR 10655 · Red Crescent 16226 · Sukhi Poribar 16767 · Kaan Pete Roi 09612-119911 · DPDC 16116 · DESCO 16120 · Titas Gas 16496 · Dhaka WASA 16162 · Power Division 16999 · BREB 16899 · Railway 131 · BRTA 16108 · Bangladesh Bank 16236 · bKash 16247 · Nagad 16167 · and 7 major government hospitals (Dhaka Medical 02-55165001, Suhrawardy 02-55026708, Chattogram 031-630179, Rajshahi 0721-775651, Sylhet MAG Osmani 0821-714613, Rangpur 0521-63630, Sher-e-Bangla Barishal 0431-64519).

## Accuracy

All numbers were verified against real sources on **28 November 2026** (see the footer in the app for the full source list). The old Fire Service number **16163 was retired on 31 Dec 2024** and is deliberately not listed — use **102**. Numbers that could not be verified from at least two independent sources were left out (e.g. Khulna Medical College Hospital, BSMMU, private ambulance firms). **In a life-threatening emergency always call 999 first.**

## Run locally

```bash
python3 -m http.server
# open http://localhost:8000/
```

No build step, no dependencies. Deploy by publishing this folder on GitHub Pages.

Built by [Nafiz](https://github.com/nafiz-xd) (nafiz-xd).
