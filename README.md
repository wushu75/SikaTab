# SikaTab

SikaTab is an early-stage customer credit book concept for small shops in Ghana. This repository contains a public landing page and a browser-only prototype. It is not a launched bookkeeping service.

## Pages

- **[Landing page](https://wushu75.github.io/SikaTab/):** product concept, features, prototype status and pilot information.
- **[Prototype demo](https://wushu75.github.io/SikaTab/Prototype/index.html):** sample customer ledger and credit-sale workflows.

> [!WARNING]
> The prototype is for sample data only. Do not enter real customer names, phone numbers, balances or other shop records. See [Prototype data](#prototype-data).

## Prototype features

The prototype demonstrates how a shop owner could:

- Record credit sales with a customer, amount, due date and optional note.
- Review customer balances and due or overdue sales.
- Record a full or partial payment against a selected sale.
- Keep a transaction history and correct an entry by recording a reversal with a reason.
- Turn a short typed sentence into an editable draft before confirming a sale.
- Draft, edit and copy a customer reminder.

### What it does not do

- **Voice:** quick entry uses typed text. It does not use a microphone or provide voice recognition in English, Twi or any other language.
- **Messaging:** it does not send WhatsApp or SMS messages. The shop owner copies a reminder and sends it themselves.
- **Back end:** there is no server, account system or production data storage.
- **Point of sale:** there is no stock management, receipts, cash-sale tracking or payment processing.

## Run locally

The pages are static HTML and do not need a build step or package installation. From the top folder of the repository, run:

```bash
python3 -m http.server 8000
```

Then open these addresses in a browser:

- Landing page: <http://localhost:8000/>
- Prototype: <http://localhost:8000/Prototype/index.html>

You can also open either `index.html` file directly in a browser. The landing page's prototype links always go to the published demo, not your local copy.

## Prototype data

The prototype keeps entries in the browser's `localStorage`. This data is unencrypted, stays in that browser and can be removed when browser data is cleared. The sample records are fictional.

To start again, choose **Reset demo data** at the bottom of the prototype. You can go back to the sample data or start with an empty book.

## Landing page setup

The settings are near the top of the root `index.html`.

| Setting | Status | What to do |
| --- | --- | --- |
| `PILOT_WHATSAPP_NUMBER` | Not set | Enter the pilot number. See below. |
| `og-image.png` | Not uploaded | Add it next to the root `index.html`. Shared links have no preview picture without it. |
| `demoUrl` | Set | Change it only if the prototype moves. |
| Web address tags (`canonical`, `og:url`, `og:image`) | Set | Change all three if the site moves. |
| `contactEmail`, `pilotUrl` | Optional, not set | Add an email address or contact page if you want one as well as WhatsApp. |

### Pilot WhatsApp number

Use international digits only, with no plus sign, spaces or brackets. For a Ghana number, use country code 233 and omit the leading local 0.

While the number is empty, the pilot buttons go to the pilot section of the page. Once it is set, they open WhatsApp with a message for the visitor to review and send. The page does not send a message automatically or enrol anyone in a pilot.

## Repository contents

```text
.
├── README.md
├── index.html              # Landing page
└── Prototype/
    └── index.html          # Browser-only prototype
```

## Licence

No licence file is included in this repository. Contact the project owner before reusing the code or assets.
