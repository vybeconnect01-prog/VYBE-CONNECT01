# VYBE CONNECT

**WATCH + MATCH + CHAT + CREATE + EARN** — Full-stack social video, live streaming, end-to-end encrypted direct messaging, creator monetization, and community platform built with React, Vite, Express, WebSockets, SQLite (`better-sqlite3`), FFmpeg, and Firebase (Auth, Firestore, and Cloud Storage).

## Architecture Overview

- **Frontend (`src/`)**: React 19 + TypeScript + Tailwind CSS v4 + Vite (`vite-plugin-pwa`).
- **Backend (`server.ts`, `server/`)**: Express + `ws` WebSocket server handling:
  - Firebase ID token verification & step-up admin protection (`requireAdminStepUp`)
  - Server-side media ingestion & H.264/AAC MP4 `+faststart` video transcoding (`ffmpeg` / `ffprobe`) with HTTP 206 byte-range streaming
  - Encrypted SQLite ledger & account persistence (`AES-256-GCM` field encryption + HMAC-SHA256 hash-chained wallet ledger & admin audit logs)
  - Encrypted private chat media (`VBM1`) + client-side `ECDH P-256 + HKDF-SHA256 + AES-GCM` E2EE DMs
  - Server-authoritative PayPal Orders v2 & Paystack payment verification, paid call billing, and creator KES withdrawal reservations
- **Firebase (`firebase-applet-config.json`, `firestore.rules`, `storage.rules`)**: Firebase Authentication, Cloud Firestore real-time listeners, and Firebase Cloud Storage.

## Prerequisites

- **Node.js** `22.x`+ (or Bun `1.x`+)
- **`ffmpeg`** and **`ffprobe`** available in `PATH` (or configured via `FFMPEG_PATH` / `FFPROBE_PATH`; bundled `ffmpeg-static` / `ffprobe-static` fallback is included)
- Firebase project configured in `firebase-applet-config.json`

## Local Setup

1. Install dependencies:
   ```bash
   npm install
   ```
2. Copy `.env.example` to `.env` and set required secrets (`VYBE_ENCRYPTION_KEY`, `BIOMETRIC_PROOF_SECRET`, `PAYPAL_*`, `PAYSTACK_*`, `GEMINI_API_KEY`, etc.). Never commit `.env` or `.vybe-data/`.
3. Start development server (Express + Vite middleware + WebSocket on port `3000`):
   ```bash
   npm run dev
   ```
4. Build and run in production mode:
   ```bash
   npm run build
   npm start
   ```

> Note: Production deployments must host the Node.js Express + WebSocket + SQLite backend (`npm start`), not a static-only CDN bundle.

## Verification & Checks

- Typecheck: `npx tsc --noEmit`
- Lint (including `firestore.rules`): `npm run lint`
- Security & Integrity Suite: `npx tsx tests/security.test.ts`
