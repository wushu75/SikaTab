SikaTab

SikaTab is an early-stage customer credit book concept for small shops in Ghana. This repository contains a public landing page and a browser-only prototype. It is not a launched bookkeeping service.

Pages

•

Landing page: product concept, features, prototype status, and pilot information.

•

Prototype demo: sample customer ledger and credit-sale workflows.

Prototype features

The prototype demonstrates how a shop owner could:

•
Record credit sales with a customer, amount, due date, and optional note.

•
Review customer balances and due or overdue sales.

•
Record a full or partial payment against a selected sale.

•
Keep a transaction history and correct an entry by recording a reversal with a reason.

•
Turn a short typed sentence into an editable draft before confirming a sale.

•
Draft and copy a customer reminder. SikaTab does not send messages.

Quick entry uses typed text. It does not use a microphone or provide voice recognition in English, Twi, or any other language.

Run locally

The pages are static HTML and do not need a build step or package installation. To serve the repository locally, run:

Bash


python3 -m http.server 8000



Then open these addresses in a browser:

•
Landing page: 
http://localhost:8000/

•
Prototype: 
http://localhost:8000/Prototype/index.html

Prototype data warning

The prototype keeps entries in the browser’s localStorage. This data is unencrypted, stays in that browser, and can be removed when browser data is cleared. The sample records are fictional. Do not enter real customer names, phone numbers, balances, or other shop records.

The prototype has no backend, account system, production data storage, WhatsApp or SMS sending, stock management, receipts, cash-sale tracking, or payment processing.

Pilot contact

The landing page does not yet have a configured WhatsApp pilot number. When one is ready, set PILOT_WHATSAPP_NUMBER near the top of the root index.html. Use international digits only. For a Ghana number, use country code 233 and omit the leading local 0.

The WhatsApp link opens a message for the visitor to review and send. It does not automatically send a message or enroll someone in a pilot.

Repository contents

Plain Text


.
├── index.html              # Landing page
└── Prototype/
    └── index.html          # Browser-only prototype



Licence

No licence file is included in this repository. Contact the project owner before reusing the code or assets.

