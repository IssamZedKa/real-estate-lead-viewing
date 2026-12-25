# Architecture — Real Estate Lead + Viewing Automation

## Overview

Captures leads, scores them, matches properties and books viewings with automatic reminders.

## Flow

```text
Lead captured and scored -> Matching properties proposed -> Viewing booked + reminders sent
```

## Demo vs production

| Layer | This demo | Production build |
|---|---|---|
| Interface | Static page (`index.html`) | Same UI embedded in store/admin, or chat channel |
| Logic | Client-side JavaScript simulation | n8n workflow / API service |
| Data | Sample data in the browser | Shopify/WooCommerce, Google Sheets or CRM |
| Messaging | Simulated messages | WhatsApp Business API / email provider |
| Credentials | None | Client's own accounts, connected by the client |

## Design decisions

- **Human in the loop:** automation prepares and drafts; a person approves
  refunds, complaints and exceptions.
- **No stored secrets:** credentials are never committed; production uses
  placeholder credential slots ("connect yours").
- **Channel-first:** flows are designed around WhatsApp, where COD customers
  in Morocco and the Gulf already order.
