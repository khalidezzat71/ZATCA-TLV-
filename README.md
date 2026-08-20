# ZATCA TLV Generator

An interactive, web-based tool that generates **ZATCA TLV Base64** strings and a **text-mode QR preview** entirely inside your browser.

## Features

- **Zero dependencies** — pure HTML + JavaScript, no npm, no CDN imports
- **100% private** — your invoice data never leaves your device; nothing is sent to any server
- **Instant results** — TLV encoding runs client-side in milliseconds
- **TLV byte breakdown table** — see each tag, length, and value at a glance
- **Text-mode QR visual** — a deterministic grid fingerprint for quick layout reference

## How to use

1. Open `index.html` in any modern browser (double-click the file, or serve it with any static host)
2. Fill in the five invoice fields:
   | Field | ZATCA Tag |
   |---|---|
   | Seller Name | 1 |
   | VAT Registration Number | 2 |
   | Invoice Timestamp (ISO 8601) | 3 |
   | Invoice Total (with VAT) | 4 |
   | VAT Amount | 5 |
3. Click **Generate TLV & QR Preview**
4. Copy the Base64 string — it is ready to embed in your ZATCA-compliant e-invoice QR code

## ZATCA TLV Encoding

Each field is encoded as a **Tag–Length–Value** (TLV) triplet:

```
[1 byte tag] [1 byte UTF-8 length] [N bytes UTF-8 value]
```

All five triplets are concatenated and the result is Base64-encoded to produce the QR code payload required by ZATCA (Saudi Arabia's Zakat, Tax and Customs Authority).

## Deployment

Because the tool is a single self-contained HTML file, you can host it on:

- GitHub Pages (just enable Pages on this repository)
- Any static CDN (Netlify, Vercel, Cloudflare Pages, …)
- A local file opened directly in a browser

No build step, no bundler, no server required.
