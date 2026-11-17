# Onboarding (Node.js)

**Bahasa / Language:** [English](#english) · [Bahasa Indonesia](#bahasa-indonesia)

---

## English

Quick start for `@ivanwilliammd/satusehat-integration`.

### Prerequisites

- Node.js 18+
- A Satu Sehat Developer account with OAuth2 credentials
- npm, yarn, or pnpm

### Step 1 — Install

```bash
npm install @ivanwilliammd/satusehat-integration
```

### Step 2 — Configure the environment

```env
SATUSEHAT_ENV=DEV           # DEV | STAGING | PROD
SATUSEHAT_CLIENT_ID=your_client_id
SATUSEHAT_CLIENT_SECRET=your_client_secret
SATUSEHAT_ORGANIZATION_ID=your_org_id
```

### Step 3 — Verify the token

```typescript
import 'dotenv/config';
import { OAuth2Client } from '@ivanwilliammd/satusehat-integration';

async function main() {
  const client = new OAuth2Client({
    clientId: process.env.SATUSEHAT_CLIENT_ID!,
    clientSecret: process.env.SATUSEHAT_CLIENT_SECRET!,
    organizationId: process.env.SATUSEHAT_ORGANIZATION_ID!,
    environment: (process.env.SATUSEHAT_ENV as 'DEV' | 'STAGING' | 'PROD') || 'DEV',
  });

  const token = await client.getToken();
  console.log('Token OK:', token !== null);
}

main();
```

`Token OK: true` means the credentials are valid.

### Step 4 — Your first POST

```typescript
import 'dotenv/config';
import {
  OAuth2Client,
  SSRequest,
  Identifier,
  HumanName,
  PayloadBuilderPatient,
} from '@ivanwilliammd/satusehat-integration';

async function main() {
  const oauth2 = new OAuth2Client({
    clientId: process.env.SATUSEHAT_CLIENT_ID!,
    clientSecret: process.env.SATUSEHAT_CLIENT_SECRET!,
    organizationId: process.env.SATUSEHAT_ORGANIZATION_ID!,
    environment: 'DEV',
  });

  const ss = new SSRequest(oauth2);

  const patient = new PayloadBuilderPatient()
    .addIdentifier(
      new Identifier({
        system: 'http://sys-ids.kemkes.go.id/nik',
        value: '3312345678901234',
      })
    )
    .addName(
      new HumanName({
        family: 'Sitorus',
        given: ['John'],
        use: 'official',
      })
    )
    .setGender('male')
    .setBirthDate('1990-01-15')
    .build();

  const response = await ss.post('Patient', patient);
  if (response.isSuccess()) {
    console.log('Patient ID:', response.getResourceId());
  } else {
    for (const msg of response.getErrorMessages()) {
      console.log('Error:', msg);
    }
  }
}

main();
```

### Next steps

- **Usage** — the full usage guide
- **FHIR-Resources** — every resource with code examples (141 builders)
- **FHIR-DataTypes** — the data type reference (33 classes)
- **PayloadBuilder** — the builder API
- **SSRequest-SSResponse** — the HTTP layer and response handling
- **Error-Handling** — validation errors and rule numbers
- **Installation** — the detailed installation guide

---

## Bahasa Indonesia

Mulai cepat untuk `@ivanwilliammd/satusehat-integration`.

### Prasyarat

- Node.js 18+
- Akun Satu Sehat Developer dengan kredensial OAuth2
- npm, yarn, atau pnpm

### Langkah 1 — Pasang

```bash
npm install @ivanwilliammd/satusehat-integration
```

### Langkah 2 — Konfigurasi environment

```env
SATUSEHAT_ENV=DEV           # DEV | STAGING | PROD
SATUSEHAT_CLIENT_ID=your_client_id
SATUSEHAT_CLIENT_SECRET=your_client_secret
SATUSEHAT_ORGANIZATION_ID=your_org_id
```

### Langkah 3 — Pastikan token

```typescript
import 'dotenv/config';
import { OAuth2Client } from '@ivanwilliammd/satusehat-integration';

async function main() {
  const client = new OAuth2Client({
    clientId: process.env.SATUSEHAT_CLIENT_ID!,
    clientSecret: process.env.SATUSEHAT_CLIENT_SECRET!,
    organizationId: process.env.SATUSEHAT_ORGANIZATION_ID!,
    environment: (process.env.SATUSEHAT_ENV as 'DEV' | 'STAGING' | 'PROD') || 'DEV',
  });

  const token = await client.getToken();
  console.log('Token OK:', token !== null);
}

main();
```

Bila muncul `Token OK: true`, kredensial Anda sah.

### Langkah 4 — POST pertama Anda

```typescript
import 'dotenv/config';
import {
  OAuth2Client,
  SSRequest,
  Identifier,
  HumanName,
  PayloadBuilderPatient,
} from '@ivanwilliammd/satusehat-integration';

async function main() {
  const oauth2 = new OAuth2Client({
    clientId: process.env.SATUSEHAT_CLIENT_ID!,
    clientSecret: process.env.SATUSEHAT_CLIENT_SECRET!,
    organizationId: process.env.SATUSEHAT_ORGANIZATION_ID!,
    environment: 'DEV',
  });

  const ss = new SSRequest(oauth2);

  const patient = new PayloadBuilderPatient()
    .addIdentifier(
      new Identifier({
        system: 'http://sys-ids.kemkes.go.id/nik',
        value: '3312345678901234',
      })
    )
    .addName(
      new HumanName({
        family: 'Sitorus',
        given: ['John'],
        use: 'official',
      })
    )
    .setGender('male')
    .setBirthDate('1990-01-15')
    .build();

  const response = await ss.post('Patient', patient);
  if (response.isSuccess()) {
    console.log('Patient ID:', response.getResourceId());
  } else {
    for (const msg of response.getErrorMessages()) {
      console.log('Error:', msg);
    }
  }
}

main();
```

### Langkah berikutnya

- **Usage** — panduan pemakaian lengkap
- **FHIR-Resources** — setiap resource dengan contoh kode (141 builder)
- **FHIR-DataTypes** — referensi tipe data (33 kelas)
- **PayloadBuilder** — API builder
- **SSRequest-SSResponse** — lapisan HTTP dan penanganan respons
- **Error-Handling** — galat validasi dan nomor aturan
- **Installation** — panduan pemasangan terperinci
