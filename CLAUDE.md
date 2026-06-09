# Next.js + SQLite (Turso) SaaS Template

## Overview
Template proyek Next.js 14 dengan integrasi Turso (SQLite WASM) untuk SaaS.

## Setup
1. Clone repo:
   ```bash
   git clone <repo-url>
   cd <repo>
   
2. Install dependencies:
   ```bash
   npm install
   
3. Run development server:
   ```bash
   npm run dev
   ```

## Database
- **Turso** digunakan sebagai database SQLite WASM.
- Konfigurasi database di `lib/db.ts`:
  ```typescript
  import { createClient } from '@libsql/client'
  const client = createClient({ url: process.env.TURSO_URL!, authToken: process.env.TURSO_TOKEN! })
  ```

## Features
- API routes dengan Next.js App Router
- Guard otentikasi (NextAuth.js)
- Migrasi database menggunakan `drizzle-kit`
- Unit test dan linting dengan ESLint + Prettier

## Development
- Unit test: `npm test`
- E2E test: `npm run test:e2e`
- Linting: `npm run lint`

## Migration
- Buat migrasi baru:
  ```bash
  npx drizzle-kit generate:sqlite
  ```
- Jalankan migrasi:
  ```bash
  npx drizzle-kit push:sqlite
  ```

## Configuration
- Variabel lingkungan:
  ```env
  TURSO_URL=your-turso-url
  TURSO_TOKEN=your-turso-token
  ```

## Example Usage
1. Buat tabel:
   ```typescript
   import { sqliteTable, text, integer } from 'drizzle-orm/sqlite-core'
   const users = sqliteTable('users', {
     id: integer('id').primaryKey(),
     name: text('name')
   })
   ```

2. Query data:
   ```typescript
   const allUsers = await client.query.users.findMany()
   ```