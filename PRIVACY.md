# Mayari Privacy Policy

_Last updated: 2026-05-09_

Mayari ("the extension") is a Chrome extension that helps students track Canvas LMS deadlines, announcements, inbox messages, and class meetings. This document describes what data the extension accesses, where that data is stored, and what is and is not done with it.

## Summary

- Mayari has **no backend server** of its own.
- It does **not** transmit, sell, share, or otherwise transfer user data to any third party.
- All data the extension handles is stored **locally in your browser**, on your device.
- The only network requests the extension makes are direct calls from your browser to the Canvas LMS instance whose URL you provide.

## What the extension accesses

When you enter your Canvas base URL and a Canvas Personal Access Token in the extension's settings, Mayari uses that token to call the Canvas REST API on your behalf. Specifically, it requests:

- Your active courses (`/api/v1/courses`)
- Upcoming assignments and submission status for those courses (`/api/v1/courses/{id}/assignments`, `/api/v1/courses/{id}/assignments/{aid}/submissions/self`)
- Recent announcements for those courses (`/api/v1/announcements`)
- Recent inbox conversations (`/api/v1/conversations`)

These requests go **directly from your browser to your school's Canvas server**. They do not pass through any server operated by the extension's author.

## What the extension stores

The following information is stored locally on your device using `chrome.storage.local`:

- Your Canvas base URL.
- Your Canvas Personal Access Token.
- The list of assignments, announcements, and inbox messages most recently fetched from Canvas.
- Locally generated reminder notifications (overdue alerts, tier reminders, custom reminders, class reminders).
- A user-managed list of class meetings (subject, link, meeting type, days, time) that you create inside the extension.
- Internal bookkeeping such as which reminders have already fired, dismissed-notification keys, and the timestamp of the last sync.

This data never leaves your browser.

## Categories of data (Chrome Web Store disclosures)

For transparency, Mayari handles the following categories of user data, all of which remain on-device:

- **Authentication information** — your Canvas Personal Access Token.
- **Personal communications** — the contents of your Canvas inbox conversations.
- **Website content** — assignment titles, descriptions, and announcement bodies fetched from Canvas.
- **Personally identifiable information** — names of senders, course names, and other identifiers that appear inside the Canvas data above.

Mayari does **not** collect health information, financial or payment information, location data, browsing history, or user-activity tracking (clicks, keystrokes, mouse position, etc.).

## How the data is used

All data is used solely to fulfill the extension's single purpose: showing you a unified countdown view of your Canvas coursework and firing timely reminder notifications before deadlines pass. Data is not used for advertising, analytics, profiling, creditworthiness assessment, or any purpose unrelated to that single purpose.

## Permissions and why they are needed

- `storage` — to persist your Canvas URL, token, fetched data, and preferences locally between sessions.
- `alarms` — to schedule recurring background checks and one-shot reminders.
- `notifications` — to display the deadline and class reminders that are the core function of the extension.
- Host permission `https://*/*` — because Canvas is self-hosted by each school, the API hostname is different for every user (e.g. `canvas.instructure.com`, `canvas.<school>.edu`, custom vanity domains). The broad host permission exists solely so that the extension can call whichever Canvas hostname you enter in settings. No other websites are contacted.

## Your control over your data

- You can clear all data the extension has stored by uninstalling Mayari; Chrome removes the extension's `chrome.storage.local` automatically.
- You can revoke the extension's ability to call Canvas at any time by deleting the Personal Access Token in Canvas (**Account → Settings → Approved Integrations**).
- You can update or replace your Canvas URL and token at any time from the extension's settings.

## Children's privacy

Mayari is intended for use by students with their own Canvas accounts. The extension does not knowingly collect any data from children that is not already present in the Canvas account the user has chosen to connect.

## Changes to this policy

If the extension's data handling changes in any material way, this document and the Chrome Web Store listing will be updated to reflect the new behavior.

## Contact

Questions about this policy can be sent to **all3ncalayan25@gmail.com**.

