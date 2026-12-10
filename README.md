# Pay-Link — Universal UPI & Wallet Deep-Link Bridge

A zero-backend, static HTTPS redirector that converts non-clickable mobile payment deep links (`upi://`, `phonepe://`, `mobikwik://`, `freecharge://`, `paytmmp://`) into clickable `https://` links for messaging apps like WhatsApp, Telegram, and SMS — with protocol allowlisting, transaction preview parsing, and a one-tap fallback UI.

**Live:** https://aashutmucollege-account.github.io/pay-link/

## Why this exists

Messaging platforms only auto-linkify `http://` and `https://` URLs. Custom app schemes such as `upi://pay?...` or `mobikwik://...` render as plain text and cannot be tapped directly by recipients.

**Pay-Link** bridges that gap without running a server or storing any user data:
1. Wraps any supported payment deep link as `?to=<URL-encoded-deeplink>`.
2. Validates the target scheme on the client against a strict allowlist.
3. Parses and displays the transaction summary (recipient, amount, account/IFSC/UPI, note) safely in the browser.
4. Immediately triggers the native wallet app redirect, with a manual **"Tap Here to Pay"** button if the browser blocks automatic app launches.

## Features

- **Zero backend & zero dependencies:** Single static `index.html` hosted on GitHub Pages — no database, no tracking, no network calls.
- **Strict protocol allowlist:** Rejects `javascript:`, `data:`, `http://`, and unknown schemes to prevent open-redirect and XSS abuse.
- **XSS-safe DOM rendering:** Transaction fields are inserted via `textContent` and `createTextNode`, never `innerHTML`.
- **Multi-wallet parameter normalization:** Extracts payee details across NPCI `upi://` (`pa`, `pn`, `am`, `tn`), Mobikwik (`account`, `ifsc`, `name`, `amount`, `note`), and Freecharge (`receiverVpa`, `receiverName`, `remarks`).
- **PhonePe Base64 payload decoding:** Decodes `phonepe://native?id=p2ppayment&data=<base64>` JSON payloads client-side and converts `initialAmount` from paise to INR (`₹`) for display while preserving the original deep link.

## Supported Schemes

| Scheme | App / Protocol | Parsed Parameters |
| --- | --- | --- |
| `upi://` | Standard NPCI UPI | `pa`, `pn`, `am`, `tn` |
| `phonepe://` | PhonePe Native | Base64 JSON `data` (`p2pPaymentCheckoutParams`, `contact`) |
| `mobikwik://` | MobiKwik | `name`, `amount`, `account`, `ifsc`, `note` |
| `freecharge://` | Freecharge | `receiverName`, `receiverVpa`, `amount`, `remarks` |
| `paytmmp://` | Paytm | `pa`, `pn`, `am`, `tn` |
| `gpay://`, `tez://`, `bhim://`, `mv://` | Google Pay, BHIM, MoneyView | Standard query params |

## Usage

Pass a URL-encoded payment deep link in the `to` query parameter:

```text
https://aashutmucollege-account.github.io/pay-link/?to=upi%3A%2F%2Fpay%3Fpa%3Dmerchant%40upi%26pn%3DStore%26am%3D100.00%26cu%3DINR
```

## Run locally

Open `index.html` directly or serve with any static HTTP server:

```bash
python -m http.server 8000
```

## Files

| File | Purpose |
| --- | --- |
| `index.html` | UI card, scheme allowlist validation, payload parser, and redirect handler |
| `README.md` | Project documentation |
| `LICENSE` | MIT License |
