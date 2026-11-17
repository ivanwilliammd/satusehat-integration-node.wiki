# Error handling

**Bahasa / Language:** [English](#english) · [Bahasa Indonesia](#bahasa-indonesia)

---

## English

How the SDK classifies SATUSEHAT FHIR API failures and what to do with each class.

### 1. Detecting failure

```typescript
const resp = await ss.post('Patient', patientPayload);

if (!resp.isSuccess()) {
  for (const msg of resp.getErrorMessages()) {
    console.log(`API error: ${msg}`);
  }
}
```

HTTP 200 does not guarantee success: a `Bundle` transaction can return 200 with `entry.response.status`
carrying the real per-resource outcome.

### 2. Classification

```typescript
import { ErrorClassifier } from '@ivanwilliammd/satusehat-integration';

const c = ErrorClassifier.classify(resp.httpCode, resp.getBody());

// c.category   one of the CAT_* constants
// c.retryable  whether the caller should retry
// c.status     the queue status that follows from it
// c.detail     the extracted message, or a generic one
```

| Constant | HTTP | Meaning | Retry |
|---|---|---|---|
| `CAT_SUCCESS` | 2xx | Accepted | — |
| `CAT_INVALID_REQUEST` | 400 | Malformed payload | no |
| `CAT_UNAUTHORIZED` | 401 | Token expired or rejected | yes, after a refresh |
| `CAT_FORBIDDEN` | 403 | Scope or organisation mismatch | no |
| `CAT_NOT_FOUND` | 404 | Resource or IHS not found | no |
| `CAT_CONFLICT` | 409 | Duplicate | no |
| `CAT_VALIDATION_ERROR` | 422 | Rule number rejected the payload | no |
| `CAT_RATE_LIMITED` | 429 | Too many requests | yes, after `Retry-After` |
| `CAT_SERVER_ERROR` | 5xx | Server side | yes, with backoff |
| `CAT_NETWORK_ERROR` | — | Transport failure | yes |
| `CAT_UNEXPECTED` | — | Anything else | depends |

`retryable` is the field to trust; do not rebuild the HTTP-code table in your own code.

### 3. Rule numbers

`SSValidationError` turns an `OperationOutcome` into something addressable:

```typescript
import { SSValidationError } from '@ivanwilliammd/satusehat-integration';

const err = SSValidationError.fromResponse(resp);

err.getRuleNumbers();     // [10101, 10402]
err.getAffectedPaths();   // ['Patient.identifier[0].value', ...]
err.isDuplicate();        // true when the rule set says duplicate
err.isDateTimeError();    // true for the date/time rules
err.getSummary();         // one line for logs
err.getParsedIssues();    // severity, path, text per issue
```

### 4. Retry that respects the classification

```typescript
async function sendWithRetry(ss: SSRequest, resource: string, payload: Record<string, unknown>) {
  for (let attempt = 0; attempt < 5; attempt++) {
    const resp = await ss.post(resource, payload);
    if (resp.isSuccess()) return resp;

    const { retryable } = ErrorClassifier.classify(resp.httpCode, resp.getBody());
    if (!retryable) return resp;

    await new Promise((r) => setTimeout(r, Math.min(2 ** attempt, 60) * 1000));
  }
  throw new Error('max retries exceeded');
}
```

### 5. Pacing

```typescript
import { RateLimiter } from '@ivanwilliammd/satusehat-integration';

const limiter = new RateLimiter(60);   // requests per minute, per process

for (const patient of patients) {
  await limiter.wait();
  await ss.post('Patient', patient);
}
```

### 6. Order of prerequisites

`Organization` → `Location` → `Practitioner` → `Patient` → `Encounter` → clinical resources. A reference
to a resource that does not exist yet fails with 400 and a rule number, not with 404.

### 7. Rules of thumb

1. Check `isSuccess()`, never the HTTP code alone.
2. Read `retryable` from the classifier instead of hard-coding status codes.
3. Never retry a 4xx; fix the payload.
4. Pace with `RateLimiter` before the server tells you to.
5. Send related resources as one transaction `Bundle` so a partial failure is visible in one response.

---

## Bahasa Indonesia

Cara SDK menggolongkan kegagalan API SATUSEHAT FHIR dan apa yang harus dilakukan per golongan.

### 1. Mendeteksi kegagalan

```typescript
const resp = await ss.post('Patient', patientPayload);

if (!resp.isSuccess()) {
  for (const msg of resp.getErrorMessages()) {
    console.log(`Galat API: ${msg}`);
  }
}
```

HTTP 200 tidak menjamin sukses: transaksi `Bundle` bisa membalas 200 sementara
`entry.response.status` membawa hasil sebenarnya per resource.

### 2. Penggolongan

```typescript
import { ErrorClassifier } from '@ivanwilliammd/satusehat-integration';

const c = ErrorClassifier.classify(resp.httpCode, resp.getBody());

// c.category   salah satu konstanta CAT_*
// c.retryable  apakah pemanggil sebaiknya mengulang
// c.status     status antrean yang mengikutinya
// c.detail     pesan yang diekstrak, atau pesan umum
```

| Konstanta | HTTP | Arti | Ulangi |
|---|---|---|---|
| `CAT_SUCCESS` | 2xx | Diterima | — |
| `CAT_INVALID_REQUEST` | 400 | Payload tidak sesuai bentuk | tidak |
| `CAT_UNAUTHORIZED` | 401 | Token kedaluwarsa atau ditolak | ya, setelah disegarkan |
| `CAT_FORBIDDEN` | 403 | Scope atau organisasi tidak cocok | tidak |
| `CAT_NOT_FOUND` | 404 | Resource atau IHS tidak ditemukan | tidak |
| `CAT_CONFLICT` | 409 | Duplikat | tidak |
| `CAT_VALIDATION_ERROR` | 422 | Payload ditolak oleh nomor aturan | tidak |
| `CAT_RATE_LIMITED` | 429 | Terlalu banyak permintaan | ya, setelah `Retry-After` |
| `CAT_SERVER_ERROR` | 5xx | Sisi server | ya, dengan backoff |
| `CAT_NETWORK_ERROR` | — | Gangguan transport | ya |
| `CAT_UNEXPECTED` | — | Selain di atas | tergantung |

Pegang field `retryable`; jangan menyusun ulang tabel kode HTTP di kode Anda sendiri.

### 3. Nomor aturan

`SSValidationError` mengubah `OperationOutcome` menjadi sesuatu yang bisa ditindak:

```typescript
import { SSValidationError } from '@ivanwilliammd/satusehat-integration';

const err = SSValidationError.fromResponse(resp);

err.getRuleNumbers();     // [10101, 10402]
err.getAffectedPaths();   // ['Patient.identifier[0].value', ...]
err.isDuplicate();        // true bila kumpulan aturan menyebut duplikat
err.isDateTimeError();    // true untuk aturan tanggal/waktu
err.getSummary();         // satu baris untuk log
err.getParsedIssues();    // severity, path, teks per issue
```

### 4. Retry yang mengikuti penggolongan

```typescript
async function sendWithRetry(ss: SSRequest, resource: string, payload: Record<string, unknown>) {
  for (let attempt = 0; attempt < 5; attempt++) {
    const resp = await ss.post(resource, payload);
    if (resp.isSuccess()) return resp;

    const { retryable } = ErrorClassifier.classify(resp.httpCode, resp.getBody());
    if (!retryable) return resp;

    await new Promise((r) => setTimeout(r, Math.min(2 ** attempt, 60) * 1000));
  }
  throw new Error('max retries exceeded');
}
```

### 5. Pengaturan laju

```typescript
import { RateLimiter } from '@ivanwilliammd/satusehat-integration';

const limiter = new RateLimiter(60);   // permintaan per menit, per proses

for (const patient of patients) {
  await limiter.wait();
  await ss.post('Patient', patient);
}
```

### 6. Urutan prasyarat

`Organization` → `Location` → `Practitioner` → `Patient` → `Encounter` → resource klinis. Referensi ke
resource yang belum ada gagal dengan 400 beserta nomor aturan, bukan 404.

### 7. Pegangan praktis

1. Periksa `isSuccess()`, jangan hanya kode HTTP.
2. Baca `retryable` dari penggolong, jangan menulis kode status sendiri.
3. Jangan pernah mengulang 4xx; perbaiki payload-nya.
4. Atur laju dengan `RateLimiter` sebelum server menegur.
5. Kirim resource terkait sebagai satu `Bundle` transaksi supaya kegagalan sebagian terlihat dalam satu
   respons.
