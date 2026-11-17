# SSRequest and SSResponse

**Bahasa / Language:** [English](#english) · [Bahasa Indonesia](#bahasa-indonesia)

---

## English

HTTP client for the SATUSEHAT FHIR R4 API with OAuth2 token management, automatic retry, and typed
response parsing.

### SSRequest

```typescript
import { OAuth2Client, SSRequest } from '@ivanwilliammd/satusehat-integration';

const oauth2 = new OAuth2Client({ env: 'DEV' });

// Constructor: (oauth2, token, baseUrl, config)
const ss = new SSRequest(oauth2, null, null, { maxRetries: 3, timeout: 30 });
```

`timeout` is in **seconds**. When `baseUrl` is omitted the client uses the FHIR endpoint of the
`OAuth2Client`; with neither, requests fail with an empty base URL rather than hitting a default host.

#### HTTP methods

```typescript
// GET (search) — second argument is the query parameter object
const resp = await ss.get('Patient', { name: 'John' });

// GET (read by ID) — the id travels in the path
const resp = await ss.get('Patient/abc-123');

// POST (create)
const resp = await ss.post('Patient', patientPayload);

// PUT (update/replace)
const resp = await ss.put('Patient/abc-123', patientPayload);

// DELETE
const resp = await ss.delete('Encounter/xyz-789');

// PATCH (FHIRPath patch)
const resp = await ss.patch('Patient/abc-123', [{ op: 'replace', path: '/active', value: true }]);

// POST a transaction Bundle
const resp = await ss.postBundle('', bundle);
```

### SSResponse

```typescript
class SSResponse {
  httpCode: number;
  body: Record<string, any>;
  content: string;

  isSuccess(): boolean;
  isError(): boolean;
  getBody(): Record<string, any>;
  getErrorMessages(): string[];
  getResourceId(): string | null;
  get(resourceType: string): string | null;   // shorthand for getResourceId()
}
```

#### Usage

```typescript
const resp = await ss.post('Patient', patientPayload);

if (resp.isSuccess()) {
  console.log(`Created Patient/${resp.getResourceId()}`);
} else {
  for (const msg of resp.getErrorMessages()) {
    console.log(`Error: ${msg}`);
  }
}
```

#### How getResourceId() resolves

1. `body['id']` — a standard create/read response
2. `Bundle.link[?].url` — the id taken from the self link
3. `Bundle.entry[0].resource.id` — the first entry of a Bundle response
4. `null` — nothing found

### Retry behaviour

#### 401 Unauthorized

- The token is refreshed automatically when an `OAuth2Client` is attached
- Exponential backoff: `2^retryCount` seconds, capped at 60 s
- Attempts: `maxRetries` (default 5)

#### 429 Rate Limited

- The `Retry-After` header is read and honoured, in seconds or as an HTTP date
- Fallback: `2^retryCount` seconds, capped at 60 s

#### 5xx Server Error

- Exponential backoff: `2^retryCount` seconds, capped at 60 s

#### 4xx Client Error

- No retry — the error is returned immediately

### Full example

```typescript
import { OAuth2Client, SSRequest, PatientBuilder, EncounterBuilder, BundleBuilder, Coding, Reference } from '@ivanwilliammd/satusehat-integration';
import { v4 as uuidv4 } from 'uuid';

async function main() {
  const oauth2 = new OAuth2Client({ env: 'DEV' });
  const ss = new SSRequest(oauth2, null, null, { maxRetries: 3 });

  const patientId = uuidv4();
  const patient = new PatientBuilder()
    .addIdentifier({ system: 'http://sys-ids.kemkes.go.id/nik', value: '3312345678901234' } as any)
    .addName({ family: 'Doe', given: ['John'], use: 'official' } as any)
    .setGender('male')
    .setBirthDate('1990-01-15')
    .setActive(true)
    .build();

  const encounterId = uuidv4();
  const encounter = new EncounterBuilder()
    .setStatus('finished')
    .setClass(new Coding({ system: 'http://terminology.hl7.org/CodeSystem/v3-ActCode', code: 'IMP', display: 'inpatient encounter' }))
    .setSubject(new Reference({ reference: `urn:uuid:${patientId}` }))
    .setServiceProvider(new Reference({ reference: `Organization/${process.env.SATUSEHAT_ORGANIZATION_ID}` }))
    .build();

  const bundle = new BundleBuilder('transaction')
    .addEntry(patient, `urn:uuid:${patientId}`)
    .addEntry(encounter, `urn:uuid:${encounterId}`)
    .build();

  const resp = await ss.postBundle('', bundle);

  if (resp.isSuccess()) {
    console.log('Bundle created');
  } else {
    for (const msg of resp.getErrorMessages()) console.log(` - ${msg}`);
  }
}

main();
```

### OAuth2Client

```typescript
import { OAuth2Client } from '@ivanwilliammd/satusehat-integration';

const oauth2 = new OAuth2Client({
  env: 'DEV',                       // DEV | STG | PROD; the host follows from this
  clientId: process.env.SATUSEHAT_CLIENT_ID,
  clientSecret: process.env.SATUSEHAT_CLIENT_SECRET,
  organizationId: process.env.SATUSEHAT_ORGANIZATION_ID,
});

const token = await oauth2.token();          // cached for 50 minutes
const fresh = await oauth2.refreshToken();   // forces a new request
```

### RateLimiter

```typescript
import { RateLimiter } from '@ivanwilliammd/satusehat-integration';

const limiter = new RateLimiter(60);   // requests per minute

for (const patient of patients) {
  await limiter.wait();
  await ss.post('Patient', patient);
}
```

The limiter is per process and uses a sliding window; it does not coordinate across workers, so a
multi-process sender needs a shared limiter or a lower per-process rate.

---

## Bahasa Indonesia

Klien HTTP untuk API SATUSEHAT FHIR R4 dengan pengelolaan token OAuth2, retry otomatis, dan pembacaan
respons bertipe.

### SSRequest

```typescript
import { OAuth2Client, SSRequest } from '@ivanwilliammd/satusehat-integration';

const oauth2 = new OAuth2Client({ env: 'DEV' });

// Konstruktor: (oauth2, token, baseUrl, config)
const ss = new SSRequest(oauth2, null, null, { maxRetries: 3, timeout: 30 });
```

`timeout` dalam **detik**. Bila `baseUrl` tidak diisi, klien memakai endpoint FHIR dari `OAuth2Client`;
bila keduanya kosong, permintaan gagal dengan base URL kosong — bukan diam-diam menembak host default.

#### Metode HTTP

```typescript
// GET (pencarian) — argumen kedua adalah objek parameter kueri
const resp = await ss.get('Patient', { name: 'John' });

// GET (baca berdasarkan ID) — id ikut di path
const resp = await ss.get('Patient/abc-123');

// POST (buat)
const resp = await ss.post('Patient', patientPayload);

// PUT (perbarui/ganti)
const resp = await ss.put('Patient/abc-123', patientPayload);

// DELETE
const resp = await ss.delete('Encounter/xyz-789');

// PATCH (patch FHIRPath)
const resp = await ss.patch('Patient/abc-123', [{ op: 'replace', path: '/active', value: true }]);

// Kirim Bundle transaksi
const resp = await ss.postBundle('', bundle);
```

### SSResponse

```typescript
class SSResponse {
  httpCode: number;
  body: Record<string, any>;
  content: string;

  isSuccess(): boolean;
  isError(): boolean;
  getBody(): Record<string, any>;
  getErrorMessages(): string[];
  getResourceId(): string | null;
  get(resourceType: string): string | null;   // singkatan dari getResourceId()
}
```

#### Pemakaian

```typescript
const resp = await ss.post('Patient', patientPayload);

if (resp.isSuccess()) {
  console.log(`Patient dibuat: ${resp.getResourceId()}`);
} else {
  for (const msg of resp.getErrorMessages()) {
    console.log(`Error: ${msg}`);
  }
}
```

#### Cara getResourceId() mencari id

1. `body['id']` — respons buat/baca yang standar
2. `Bundle.link[?].url` — id diambil dari tautan self
3. `Bundle.entry[0].resource.id` — entri pertama pada respons Bundle
4. `null` — tidak ditemukan

### Perilaku retry

#### 401 Unauthorized

- Token disegarkan otomatis bila ada `OAuth2Client` terpasang
- Backoff eksponensial: `2^retryCount` detik, dibatasi 60 detik
- Jumlah percobaan: `maxRetries` (bawaan 5)

#### 429 Rate Limited

- Header `Retry-After` dibaca dan diikuti, dalam detik maupun sebagai tanggal HTTP
- Bila tidak ada: `2^retryCount` detik, dibatasi 60 detik

#### 5xx Server Error

- Backoff eksponensial: `2^retryCount` detik, dibatasi 60 detik

#### 4xx Client Error

- Tidak diulang — galat langsung dikembalikan

### Contoh lengkap

```typescript
import { OAuth2Client, SSRequest, PatientBuilder, EncounterBuilder, BundleBuilder, Coding, Reference } from '@ivanwilliammd/satusehat-integration';
import { v4 as uuidv4 } from 'uuid';

async function main() {
  const oauth2 = new OAuth2Client({ env: 'DEV' });
  const ss = new SSRequest(oauth2, null, null, { maxRetries: 3 });

  const patientId = uuidv4();
  const patient = new PatientBuilder()
    .addIdentifier({ system: 'http://sys-ids.kemkes.go.id/nik', value: '3312345678901234' } as any)
    .addName({ family: 'Doe', given: ['John'], use: 'official' } as any)
    .setGender('male')
    .setBirthDate('1990-01-15')
    .setActive(true)
    .build();

  const encounterId = uuidv4();
  const encounter = new EncounterBuilder()
    .setStatus('finished')
    .setClass(new Coding({ system: 'http://terminology.hl7.org/CodeSystem/v3-ActCode', code: 'IMP', display: 'inpatient encounter' }))
    .setSubject(new Reference({ reference: `urn:uuid:${patientId}` }))
    .setServiceProvider(new Reference({ reference: `Organization/${process.env.SATUSEHAT_ORGANIZATION_ID}` }))
    .build();

  const bundle = new BundleBuilder('transaction')
    .addEntry(patient, `urn:uuid:${patientId}`)
    .addEntry(encounter, `urn:uuid:${encounterId}`)
    .build();

  const resp = await ss.postBundle('', bundle);

  if (resp.isSuccess()) {
    console.log('Bundle dibuat');
  } else {
    for (const msg of resp.getErrorMessages()) console.log(` - ${msg}`);
  }
}

main();
```

### OAuth2Client

```typescript
import { OAuth2Client } from '@ivanwilliammd/satusehat-integration';

const oauth2 = new OAuth2Client({
  env: 'DEV',                       // DEV | STG | PROD; host mengikuti nilai ini
  clientId: process.env.SATUSEHAT_CLIENT_ID,
  clientSecret: process.env.SATUSEHAT_CLIENT_SECRET,
  organizationId: process.env.SATUSEHAT_ORGANIZATION_ID,
});

const token = await oauth2.token();          // disimpan 50 menit
const fresh = await oauth2.refreshToken();   // memaksa permintaan baru
```

### RateLimiter

```typescript
import { RateLimiter } from '@ivanwilliammd/satusehat-integration';

const limiter = new RateLimiter(60);   // permintaan per menit

for (const patient of patients) {
  await limiter.wait();
  await ss.post('Patient', patient);
}
```

Pembatas ini berlaku per proses dengan jendela bergerak; ia tidak berkoordinasi antar-worker, jadi
pengirim multi-proses butuh pembatas bersama atau laju per-proses yang lebih rendah.
