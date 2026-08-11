# Phishing Simulator

A lightweight Django application for running authorized phishing awareness
campaigns. Security teams can compose a campaign, send simulated phishing
emails to a list of recipients, and track who clicks the embedded link —
without collecting anything beyond what's needed to identify who should
receive follow-up security training.

## Why

Employee-facing phishing simulations are a standard part of security
awareness programs (similar in spirit to tools like GoPhish). This project
is a from-scratch reimplementation built to explore secure-by-design web
app development: cryptographically secure per-recipient tracking tokens,
hardened Django settings, and a clean separation between the "attack"
surface (email + tracking link) and the reporting dashboard.

## Features
- Create campaigns with a custom sender name/address, subject, and raw HTML body
- Bulk recipient upload
- Unique, unguessable tracking token per recipient (`secrets.token_urlsafe`)
- Click logging with timestamp + IP
- Educational landing page shown immediately after a click
- Campaign results dashboard (sent vs. clicked)

## ⚠️ Responsible use

This tool is intended **only** for authorized internal security awareness
programs where recipients have consented to participate (e.g. via
organizational policy). Using it to send unsolicited phishing emails to
people who have not agreed to this is illegal in most jurisdictions.

## Tech stack
Django · SQLite/PostgreSQL · SMTP (Gmail/SendGrid) · deployed on PythonAnywhere with HTTPS