# Let Me Fly

Private, invite-only 3D travel globe for recording multi-leg journeys, photo archives, and time-limited read-only shares. Built with TypeScript, React, Three.js, Cloudflare Workers, and an independent Node/SQLite runtime.

![Let Me Fly 3D travel globe](assets/demo-globe.png)

## Overview

Travel logs usually split across map pins, camera rolls, and loose folders. Let Me Fly keeps stops, transport modes, dates, tags, multi-leg paths, and photos inside editable trips rendered on an interactive 3D globe, with member-scoped isolation and recoverable backups.

## Architecture

- Authorization relies strictly on the server-side session `memberId`; client-supplied member identifiers are never trusted for access control.
- Owner and invited friend spaces stay separate behind one-time invite codes, bounded member slots, and no public registration.
- Domain boundaries stay shared across two runtimes: Cloudflare Workers (D1 and R2) and a standalone Node deployment (SQLite and local media storage).
- JSON, CSV, and full ZIP archive imports pass through schema mapping, row-level preflight validation, duplicate detection, and retryable commits, with batch-level undo within the retention window.
- Share links store hashed tokens only and expose a single selected trip without widening access to accounts or other journeys. The Service Worker caches versioned static assets only and excludes private APIs and share HTML.

## Stack

TypeScript, React, Vite, Three.js (`globe.gl`), Drizzle ORM, Cloudflare Workers (D1 / R2), Node.js, and SQLite.

## Documentation

- [Architecture overview](docs/architecture.md)
- [Verification notes](docs/validation.md)

Application source and member records remain private.
