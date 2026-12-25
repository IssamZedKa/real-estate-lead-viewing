# Real Estate Lead + Viewing Automation

![Cover](cover.jpg)

**Live demo:** https://issamzedka.github.io/real-estate-lead-viewing/
**Portfolio:** https://issamzedka.github.io/issam-services/

## Problem

Property leads arrive from many channels and viewing bookings get lost in chats.

## Solution

Captures leads, scores them, matches properties and books viewings with automatic reminders.

## Features

- Lead capture and scoring
- Property matching
- Viewing booking flow
- Reminder messages to lead and agent

## How it works

1. Lead captured and scored
2. Matching properties proposed
3. Viewing booked + reminders sent

## Tech stack

HTML, CSS, JavaScript (static demo); production: CRM + WhatsApp + calendar

## Repository structure

```text
.
├── index.html          # Live demo (GitHub Pages entry point)
├── docs/
│   ├── architecture.md # System design and data flow
│   └── setup.md        # Local run + production setup
├── .gitignore
└── README.md
```

## Running locally

No build step. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Production version

This repository is the interactive demo. The production build connects the
same flow to real systems (store platform, WhatsApp Business API, CRM/Sheets,
n8n workflows) with the client's own credentials — see
[docs/setup.md](docs/setup.md). No real customer data or credentials are
stored in this repository.

## Author

**Issam ZedKa — ZedKa Automation**
AI automation for e-commerce: WhatsApp orders, COD confirmation, automatic
invoices and fast customer replies for Shopify and WordPress/WooCommerce.
