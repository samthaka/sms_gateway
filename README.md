# Sms Talk

**A desktop-to-Android SMS gateway for turning spreadsheet data into
user-approved message batches.**

Sms Talk pairs a desktop app with an Android phone over a local network. Prepare
a personalized batch from an Excel workbook on desktop, send it to the paired
phone, then review sending and delivery outcomes in either app. The phone sends
through its default SIM, and a person must confirm each batch before sending
starts.

This project brings together a desktop workflow, native mobile capabilities,
and a secure, typed API in a TypeScript monorepo.

## What it does

- **Build batches from spreadsheets:** Import `.xls` and `.xlsx` workbooks,
  choose a worksheet and phone-number column, and compose messages with
  spreadsheet-column placeholders.
- **Pair devices locally:** Connect a phone to the desktop gateway by scanning a
  short-lived QR code.
- **Keep a human in control:** Review and confirm a batch on the phone before
  messages are submitted using its default SIM.
- **Track the full queue lifecycle:** View queued, failed, sent, and—when a
  carrier report is available—delivered or not-delivered messages on both
  devices. Retry or delete failed jobs.
- **Use the app your way:** Both apps support light and dark themes.

## How it works

```text
Excel workbook
      │ import, select columns, compose
      ▼
Desktop app ── HTTPS over local network ──► Android app
      │                                      │
      │ queue and status                     │ user confirms batch
      ◄──────────── job results ─────────────┘
                                             ▼
                                    Android default SIM
```

The desktop app owns the local gateway and message queue. The Android app pairs
with it, claims jobs one at a time, and reports their outcomes. Shared
TypeScript packages keep API contracts, request validation, and queue rules
consistent across the apps.

## Engineering highlights

- **Trust established during pairing:** A time-limited, single-use code and
  gateway identity are shared through the QR flow. The phone checks the
  gateway's server ID and certificate pin before submitting the pairing code.
- **Protected device credentials:** The desktop stores token hashes; Android
  stores its pairing credential using Keystore-backed encrypted storage.
  Gateway requests use HTTPS with certificate pinning on Android.
- **Explicit job lifecycle:** Jobs move through validated states, use
  idempotent identifiers, and require an explicit retry after failure. Jobs
  left in an uncertain sending state are failed rather than automatically
  resent, reducing the risk of duplicate texts.
- **Shared, testable boundaries:** API types, runtime schemas, and
  platform-independent queue rules live in separate workspaces and have
  focused tests.

## Architecture

| Workspace | Responsibility |
| --- | --- |
| [`apps/desktop`](./apps/desktop) | Electron app, spreadsheet workflow, LAN HTTPS gateway, pairing, and queue |
| [`apps/mobile`](./apps/mobile) | React Native Android app, QR scanning, secure pairing storage, and SMS sending |
| [`packages/shared-contracts`](./packages/shared-contracts) | Shared API and message types |
| [`packages/validation`](./packages/validation) | Runtime validation for API payloads |
| [`packages/message-core`](./packages/message-core) | Platform-independent message state transitions |
| [`packages/api-client`](./packages/api-client) | Typed client used by the mobile app |

## Project scope

The complete gateway workflow currently targets Android. An iOS project is
included, but pinned gateway transport and SMS delivery are not implemented for
iOS. Delivery reports depend on carrier and recipient-network support; a
message can remain **Sent** when no report arrives. Carrier charges may apply.

## Run locally

**Requirements:** Node.js 22.11 or newer and npm. Android development also
requires Android Studio/SDK, Java 21, and an emulator or connected device.

Build the workspaces and start the desktop app:

```sh
npm install
npm run build
npm run desktop
```

For Android, start Metro in one terminal:

```sh
npm run mobile:start
```

Then build and launch the app from another terminal:

```sh
npm run android
```

Keep the desktop app running while using the phone. In the mobile app, scan the
desktop's QR code to pair. On desktop, import a workbook, create a personalized
batch, and queue it to the paired phone. Confirm sending on the phone.

## Tests

Run the repository test suite:

```sh
npm test
```

This builds the shared packages and desktop app, then runs the desktop,
message-core, validation, and mobile test suites.
