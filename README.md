# ITR-2 Worksheet — FY 2025-26 (AY 2026-27)

A **free, single-file** income-tax worksheet for Indian filers. Drop in your **AIS PDF** and it extracts your income, compares the **old vs new tax regime**, and shows exactly where each number goes on the income-tax portal.

**Everything runs inside your browser. Your documents never leave your device.**

▶️ **Try it live:** https://noswear94.github.io/itr2-worksheet/ — or download `index.html` and open it offline (recommended for peace of mind).

> ⚠️ **Not tax advice.** This is a personal worksheet, not the official portal. Always treat **Form 26AS** as the final word on TDS/TCS and verify against the portal's own computation before filing at [incometax.gov.in](https://incometax.gov.in).

---

## What it does

- **Reads your AIS locally** — upload the Annual Information Statement PDF (Form 16 and Form 26AS optional) and it auto-fills salary, capital gains, dividends, interest, and TDS/TCS.
- **Capital gains handling** — STCG (§111A) and LTCG (§112A), including **grandfathered** pre-2018 holdings and flags for rows with missing cost.
- **Old vs new regime, live** — FY 2025-26 slabs per Finance Act 2025, §87A rebate (with new-regime marginal relief), standard deduction, surcharge, and 4% cess. Tells you which regime is cheaper and your expected refund / tax payable.
- **Copy-paste map** — every computed number, comma-free and portal-ready, mapped to its exact location on the e-filing portal.
- **HRA exemption helper** and an end-to-end **pre-submit checklist**.
- **Save / restore** your entries as a local JSON file. Nothing is stored online.

## Privacy

This is a single HTML file that runs **entirely in your browser**. It makes **exactly one network request** — to load the open-source [Mozilla pdf.js](https://mozilla.github.io/pdf.js/) reader from a public CDN so it can read your PDFs. There is **no server, no tracking, no account, and no upload** of your data. You can verify this yourself in your browser's DevTools → Network tab.

## How to use

1. **Download** `index.html` (click it above → *Download raw file*), or use the [live version](https://noswear94.github.io/itr2-worksheet/).
2. **Open it locally** — double-click the downloaded file to open it in any modern browser (Chrome, Edge, Firefox, Safari).
3. **Upload your AIS** PDF — or skip uploads entirely; every field is hand-editable and rows can be added to any table.
4. **Review each section** against your own documents. The extractor targets the standard AIS layout and flags anything it wasn't sure about — you are the final check.
5. Pick your regime, use the copy-paste map, and file on the portal.

No installation, no build step, no dependencies to fetch beyond the one CDN script.

## AIS password (if your PDF is locked)

- **AIS:** PAN in lowercase + Date of Birth as `DDMMYYYY` — e.g. `abcpe1234f01011995`
- **Form 16:** usually PAN in lowercase, or PAN + DOB

The tool prompts for the password if needed; it's used only in your browser to unlock the PDF.

## Known simplifications

- Surcharge above ₹50L is applied **without marginal relief**, and the 15% cap on surcharge for §111A/§112A gains is not modelled — if you're near a surcharge threshold, trust the portal's figure.
- 234B / 234C interest is not modelled (only arises if you owe more than ₹10,000 beyond TDS).
- The AIS/Form 16/26AS parsers are best-effort and built for the standard TRACES layouts. Non-standard layouts may not parse — enter values by hand.

## Contributing

It's one plain HTML + JavaScript file with no framework — **read the code, verify the tax math, and improve it.** Issues and pull requests are welcome, especially:

- AIS / Form 16 / 26AS layouts that don't parse correctly (please describe the layout, don't share personal data).
- Any computation that doesn't match the portal for your case.
- Additional schedules or deductions.

## Disclaimer

This project is provided as-is, for personal use, with no warranty. It is **not** a substitute for professional tax advice or the official income-tax portal. The authors accept no liability for filing decisions made using it. Verify every figure against Form 16, Form 26AS, and the portal's own computation before filing.

## License

MIT — free to use, share, and modify.
