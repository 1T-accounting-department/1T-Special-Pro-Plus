# 1T

A lightweight, offline-first point-of-sale and inventory management application for small businesses, built as a Progressive Web App.

## Overview

1T is a mobile-first accounting and point-of-sale application designed for small retail businesses. Modeled after the core workflow of 1C, it provides inventory management, sales processing, client records, and financial reporting in a single lightweight interface.

The application runs entirely in the browser as a Progressive Web App, requiring no installation, server, or account registration. All data is stored locally on the device, with optional synchronization through Telegram Cloud Storage when used as a Telegram Mini App. Data can also be exported and imported manually as a file for backup or transfer between devices.

## Features

- Point-of-sale checkout with cart management and stock validation
- Inventory management with unit of measure, cost price, category, and notes
- Multi-currency pricing (UAH, USD, EUR, CNY) with configurable exchange rates
- Client records with phone numbers (country code selection) and purchase history
- Credit sales with client balance tracking and payment recording
- Product returns with automatic stock restoration
- Product filter by category and low-stock items, in the register and in the product list
- Checkout discount (percent or fixed amount) shown on receipts and deducted from profit
- Optional seller field on each sale, with per-seller totals in reports
- Payment method (cash / card) with a breakdown in reports
- Full sales history with search by client, product or seller
- Expenses and net profit after expenses
- Stocktake: enter actual counts and apply the differences
- Close the day: shareable text summary of today's results
- Product photos (stored on the device, included in the backup file, synced via Telegram CloudStorage inside the bot)
- Quiet backup reminder (a dot on the Reports tab after 7 days without a backup)
- Permanent per-client discount, applied automatically at checkout when the client is chosen
- Suppliers and purchases: purchase records add stock and update the product cost price
- Revenue chart for the last 14 days in reports
- Animations: smooth list appearance, growing chart bars, count-up totals in reports, button press feedback, animated dialogs and a checkmark with confetti after a sale (three modes in Settings: Full / Light / Off; disabled automatically when the device asks for reduced motion)
- Two prices per product (retail / wholesale) with a retail-wholesale switch in the register; wholesale sales are tagged in history
- Product photos sync through Telegram CloudStorage (small thumbnails, up to 150 photos)
- Low-stock warning after a sale
- Archive system for incoming inventory, with expiration dates and automatic removal
- Sales reports with revenue, profit, and top-product breakdowns
- Local data storage with manual export/import for backup and device transfer
- Optional sync via Telegram Cloud Storage when run as a Telegram Mini App
- Interface available in ten languages

## Deployment

1T is a static, self-contained web application (HTML, CSS, and JavaScript) with no backend dependencies. It can be hosted on any static file host, such as GitHub Pages, and installed to a device's home screen as a Progressive Web App. It can also be embedded as a Telegram Mini App or wrapped in a WebView for a native Android package.

## Disclaimer

1T is an independent project and is not affiliated with, endorsed by, or connected to 1C Company or any of its products.
