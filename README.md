# Template Autofill Web

A tiny browser-based utility that fills `{{placeholders}}` in a template using free-form notes.

## Why
Inspired by repeated requests in automation communities for a simple "template + free-form input" autofill workflow without API keys or login.

## Features
- Local-only processing in the browser
- Supports placeholder style: `{{field_name}}`
- Parses note lines like `field: value`, `field：value`, or `field - value`
- No backend, no dependencies

## Run locally
Open `index.html` directly in browser.

## Deploy (Vercel)
Static deployment via `vercel.json`.
