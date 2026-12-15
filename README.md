# Real Estate Lead + Viewing Automation

Live demo: https://issamzedka.github.io/real-estate-lead-viewing/

A practical workflow automation for real estate agencies and brokers: a buyer or renter inquiry is scored, matched with properties, booked for a viewing, and turned into a ready-to-send reminder — so no lead sits forgotten in an inbox.

## What it does

- **Lead capture** — name, contact, buy/rent intent, property type, preferred area, rooms, budget, timeline, financing, source and message.
- **Lead scoring 0–100** — from budget, timeline, financing readiness, clarity of area/type, reachable contact and message detail. Labelled 🔥 **Hot** (≥70) / **Warm** (≥40) / **Cold**, with the reasons listed and a clear next action.
- **Property matching** — sample listings (Casablanca, Rabat, Marrakech, Dubai) ranked by area, type, rooms and budget fit, with a match percentage, size, features and price (sale or monthly rent).
- **Viewing booking** — pick a day and time slot; hot leads move straight to the Viewing stage.
- **Reminder drafts** — personalised WhatsApp message in English, WhatsApp in Arabic (RTL), and an email version, with one-click copy.
- **Pipeline dashboard** — New → Contacted → Qualified → Viewing → Won, with total / hot / warm / cold / viewings-booked stats and move-forward buttons.
- **CSV export** — `real-estate-leads.csv` with score, label, stage, viewing slot and matched property refs (UTF-8 BOM for Excel).
- Animated 4-step workflow (captured → scored → matched → viewing + reminder) with light mobile vibration.

## Why agencies need it

Portals, Facebook and WhatsApp bring inquiries at all hours. Without a system, hot buyers wait while agents chase cold leads. This workflow answers in minutes, prioritises the leads most likely to close, books the viewing, and keeps every lead visible in one pipeline.

## Built by

**Issam** — AI automation & e-commerce specialist (4+ years across Shopify, sales and customer support in Morocco and Dubai).

- Portfolio: https://issamzedka.github.io/issam-services/
- GitHub: https://github.com/IssamZedKa
- Fiverr: https://www.fiverr.com/issam_zedka

Single-file HTML/CSS/JS demo, no dependencies. In production this connects to a CRM, property database, calendar and WhatsApp Business / email sending.
