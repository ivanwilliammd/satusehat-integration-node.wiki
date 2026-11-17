# Installation (Node.js)

**Bahasa / Language:** [English](#english) · [Bahasa Indonesia](#bahasa-indonesia)

---

## English

---

### Requirements

- **Node.js**: 18+
- **npm** or **yarn** or **pnpm**: Latest
- **TypeScript**: 5.0+ (optional but recommended)
- **Satu Sehat Account**: OAuth2 client credentials from [developer portal](https://satusehat.kemkes.go.id/platform/docs/id)

---

### Installation Steps

### 1. Install the package

```bash
npm install @ivanwilliammd/satusehat-integration
```

Or with yarn / pnpm:

```bash
yarn add @ivanwilliammd/satusehat-integration
pnpm add @ivanwilliammd/satusehat-integration
```

### 2. Install TypeScript types (if needed)

TypeScript types are bundled. If using an older version:

```bash
npm install --save-dev @types/node
```

### 3. Configure environment

```env
# Environment: DEV (development), STAGING, or PROD (production)
SATUSEHAT_ENV=DEV

# OAuth2 credentials from Satu Sehat Developer Portal
SATUSEHAT_CLIENT_ID=your_client_id_here
SATUSEHAT_CLIENT_SECRET=your_client_secret_here

# Your organization IHS number
SATUSEHAT_ORGANIZATION_ID=your_org_ihs_number_here
```

In Node.js, use `dotenv` to load `.env`:

```bash
npm install dotenv
```

```typescript
import 'dotenv/config';
```

Or in `package.json` scripts:

```json
{
  "scripts": {
    "start": "node --env-file=.env dist/index.js",
    "dev": "ts-node --env-file=.env src/index.ts"
  }
}
```

### 4. TypeScript configuration

Ensure `tsconfig.json` includes:

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "outDir": "./dist",
    "rootDir": "./src"
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules"]
}
```

### 5. ESM / CommonJS

The package supports both ESM and CommonJS:

**ESM** (`"type": "module"` in package.json):

```typescript
import { OAuth2Client, SSRequest } from 'satusehat-integration';
```

**CommonJS**:

```typescript
const { OAuth2Client, SSRequest } = require('satusehat-integration');
```

---

### Environment Variables Reference

| Variable | Required | Values | Description |
|----------|----------|--------|-------------|
| `SATUSEHAT_ENV` | Yes | `DEV`, `STAGING`, `PROD` | API environment |
| `SATUSEHAT_CLIENT_ID` | Yes | string | OAuth2 client ID |
| `SATUSEHAT_CLIENT_SECRET` | Yes | string | OAuth2 client secret |
| `SATUSEHAT_ORGANIZATION_ID` | Yes | IHS number | Your organization ID |
| `SATUSEHAT_FHIR_BASE_URL` | No | URL | Override FHIR base URL |

---

### Verifying Installation

```typescript
import 'dotenv/config';
import { OAuth2Client } from 'satusehat-integration';

async function main() {
  const client = new OAuth2Client({
    clientId: process.env.SATUSEHAT_CLIENT_ID!,
    clientSecret: process.env.SATUSEHAT_CLIENT_SECRET!,
    organizationId: process.env.SATUSEHAT_ORGANIZATION_ID!,
    environment: (process.env.SATUSEHAT_ENV as 'DEV' | 'STAGING' | 'PROD') || 'DEV',
  });

  console.log('Organization ID:', client.organizationId);
  console.log('FHIR Base URL:', client.fhirBaseUrl);

  try {
    const token = await client.getToken();
    console.log('Token OK:', token ? 'yes' : 'no');
  } catch (err) {
    console.error('Token error:', err);
  }
}

main();
```

---

### Satu Sehat Developer Portal Setup

1. Register at https://satusehat.kemkes.go.id/developer
2. Create OAuth2 application (Web Application type)
3. Generate client credentials
4. Request scopes: `read:Patient`, `write:Patient`, `read:Encounter`, `write:Encounter`, etc.
5. Register public key (required for JWT authentication)
6. Whitelist your server IP in the developer portal

---

### Project Structure

```
my-satusehat-app/
├── .env
├── package.json
├── tsconfig.json
├── src/
│   └── index.ts
└── dist/
```

---

### Dependencies

The library uses these peer dependencies:

| Package | Required | Purpose |
|---------|----------|---------|
| `node-fetch` | Only Node < 18 | HTTP client polyfill |

Optional dev dependencies for TypeScript projects:

| Package | Purpose |
|---------|---------|
| `typescript` | TypeScript compiler |
| `ts-node` | TypeScript REPL / dev runner |
| `dotenv` | `.env` file loading |
| `@types/node` | Node.js type definitions |
| `vitest` or `jest` | Testing |
---

## Bahasa Indonesia

### Kebutuhan

- **Node.js**: 18+
- **npm**, **yarn**, atau **pnpm**: versi terbaru
- **TypeScript**: 5.0+ (opsional, dianjurkan)
- **Akun Satu Sehat**: kredensial OAuth2 dari [portal developer](https://satusehat.kemkes.go.id/platform/docs/id)

### Langkah pemasangan

#### 1. Pasang paket

```bash
npm install @ivanwilliammd/satusehat-integration
```

Atau lewat yarn / pnpm:

```bash
yarn add @ivanwilliammd/satusehat-integration
pnpm add @ivanwilliammd/satusehat-integration
```

#### 2. Tipe TypeScript

Tipe sudah dibundel di dalam paket. Untuk versi lama, pasang `@types/node`:

```bash
npm install --save-dev @types/node
```

#### 3. Konfigurasi environment

```env
# Environment: DEV (pengembangan), STAGING, atau PROD (produksi)
SATUSEHAT_ENV=DEV

# Kredensial OAuth2 dari Satu Sehat Developer Portal
SATUSEHAT_CLIENT_ID=your_client_id_here
SATUSEHAT_CLIENT_SECRET=your_client_secret_here

# IHS number organisasi Anda
SATUSEHAT_ORGANIZATION_ID=your_org_ihs_number_here
```

Di Node.js, muat `.env` dengan `dotenv`:

```bash
npm install dotenv
```

```typescript
import 'dotenv/config';
```

Atau langsung di skrip `package.json`:

```json
{
  "scripts": {
    "start": "node --env-file=.env dist/index.js",
    "dev": "ts-node --env-file=.env src/index.ts"
  }
}
```

#### 4. Konfigurasi TypeScript

Pastikan `tsconfig.json` memuat:

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "outDir": "./dist",
    "rootDir": "./src"
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules"]
}
```

#### 5. ESM / CommonJS

Paket mendukung keduanya:

**ESM** (`"type": "module"` di package.json):

```typescript
import { OAuth2Client, SSRequest } from 'satusehat-integration';
```

**CommonJS**:

```typescript
const { OAuth2Client, SSRequest } = require('satusehat-integration');
```

### Referensi variabel environment

| Variabel | Wajib | Nilai | Keterangan |
|----------|-------|-------|------------|
| `SATUSEHAT_ENV` | Ya | `DEV`, `STAGING`, `PROD` | Lingkungan API |
| `SATUSEHAT_CLIENT_ID` | Ya | string | OAuth2 client ID |
| `SATUSEHAT_CLIENT_SECRET` | Ya | string | OAuth2 client secret |
| `SATUSEHAT_ORGANIZATION_ID` | Ya | IHS number | ID organisasi Anda |
| `SATUSEHAT_FHIR_BASE_URL` | Tidak | URL | Menimpa base URL FHIR |

### Memastikan pemasangan berhasil

```typescript
import 'dotenv/config';
import { OAuth2Client } from 'satusehat-integration';

async function main() {
  const client = new OAuth2Client({
    clientId: process.env.SATUSEHAT_CLIENT_ID!,
    clientSecret: process.env.SATUSEHAT_CLIENT_SECRET!,
    organizationId: process.env.SATUSEHAT_ORGANIZATION_ID!,
    environment: (process.env.SATUSEHAT_ENV as 'DEV' | 'STAGING' | 'PROD') || 'DEV',
  });

  console.log('Organization ID:', client.organizationId);
  console.log('FHIR Base URL:', client.fhirBaseUrl);

  try {
    const token = await client.getToken();
    console.log('Token OK:', token ? 'yes' : 'no');
  } catch (err) {
    console.error('Token error:', err);
  }
}

main();
```

### Penyiapan di Satu Sehat Developer Portal

1. Daftar di https://satusehat.kemkes.go.id/developer
2. Buat aplikasi OAuth2 (tipe Web Application)
3. Buat kredensial client
4. Minta scope: `read:Patient`, `write:Patient`, `read:Encounter`, `write:Encounter`, dan seterusnya
5. Daftarkan public key (wajib untuk autentikasi JWT)
6. Masukkan IP server Anda ke whitelist di portal

### Struktur proyek

```
my-satusehat-app/
├── .env
├── package.json
├── tsconfig.json
├── src/
│   └── index.ts
└── dist/
```

### Dependensi

Pustaka ini memakai peer dependency berikut:

| Paket | Wajib | Kegunaan |
|-------|-------|----------|
| `node-fetch` | Hanya Node < 18 | Polyfill klien HTTP |

Dependensi dev opsional untuk proyek TypeScript:

| Paket | Kegunaan |
|-------|----------|
| `typescript` | Kompilator TypeScript |
| `ts-node` | REPL / runner pengembangan |
| `dotenv` | Memuat berkas `.env` |
| `@types/node` | Definisi tipe Node.js |
| `vitest` atau `jest` | Pengujian |
