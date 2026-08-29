# SSRequest & SSResponse

HTTP client for SATUSEHAT FHIR API with OAuth2 token management, automatic retry, and typed response parsing.

---

## SSRequest

```typescript
import { SSRequest } from '@satusehat/integration-node';

const ss = new SSRequest({
  baseURL: 'https://api-satusehat.kemkes.go.id/fhir-r4/v1',
  token: 'your-bearer-token',
  maxRetries: 3,
  timeout: 30000,
});
```

### HTTP Methods

```typescript
// GET (search)
const resp = await ss.get('Patient', { name: 'John' });

// GET (read by ID)
const resp = await ss.get('Patient/abc-123');

// POST (create)
const resp = await ss.post('Patient', patientPayload);

// PUT (update/replace)
const resp = await ss.put('Patient/abc-123', patientPayload);

// DELETE
const resp = await ss.delete('Encounter/xyz-789');
```

---

## SSResponse

```typescript
class SSResponse {
  httpCode: number;
  body: Record<string, unknown>;
  content: string;

  isSuccess(): boolean;
  isError(): boolean;
  getHTTPStatus(): number;
  getBody(): Record<string, unknown>;
  getErrorMessages(): string[];
  getResourceId(): string | null;
  get(key: string): string | null;
}
```

### Usage

```typescript
const resp = await ss.post('Patient', patientPayload);

if (resp.isSuccess()) {
  const patientId = resp.getResourceId();
  console.log(`Created Patient/${patientId}`);
} else {
  for (const msg of resp.getErrorMessages()) {
    console.log(`Error: ${msg}`);
  }
}
```

### GetResourceId() Resolution

1. `body['id']` — standard resource create/read response
2. `Bundle.link[?].url` — extract ID from self link
3. `Bundle.entry[0].resource.id` — first entry in Bundle response
4. `null` — not found

---

## Retry Behavior

### 401 Unauthorized
- Refresh token automatically if OAuth2 is configured
- Exponential backoff: `2^retryCount` seconds (max 60s)
- Max retries: `maxRetries` (default 5)

### 429 Rate Limited
- Read `Retry-After` header, sleep that many seconds
- Fallback: `2^retryCount` seconds, capped at 60s

### 5xx Server Error
- Exponential backoff: `2^retryCount` seconds, capped at 60s

### 4xx Client Error
- No retry — return immediately

---

## Full Example

```typescript
import { SSRequest } from '@satusehat/integration-node';
import { PatientBuilder, EncounterBuilder, BundleBuilder } from '@satusehat/integration-node';
import { v4 as uuidv4 } from 'uuid';

async function main() {
  const ss = new SSRequest({
    baseURL: 'https://api-satusehat.kemkes.go.id/fhir-r4/v1',
    token: process.env.SS_TOKEN,
    maxRetries: 3,
  });

  const patientId = uuidv4();
  const patient = new PatientBuilder()
    .setNik('3312345678901234')
    .setName({ family: 'Doe', given: ['John'], use: 'official' })
    .setGender('male')
    .setBirthDate('1990-01-15')
    .setActive(true)
    .build();

  const encounterId = uuidv4();
  const encounter = new EncounterBuilder()
    .setStatus('finished')
    .setClass({ code: 'IMP', display: 'inpatient encounter' })
    .setPatient(`urn:uuid:${patientId}`)
    .setServiceProvider(`Organization/${orgId}`)
    .build();

  const bundle = new BundleBuilder()
    .setType('transaction')
    .setTimestamp(new Date().toISOString())
    .addEntry({
      fullUrl: `urn:uuid:${patientId}`,
      resource: patient,
      request: { method: 'POST', url: 'Patient' },
    })
    .addEntry({
      fullUrl: `urn:uuid:${encounterId}`,
      resource: encounter,
      request: { method: 'POST', url: 'Encounter' },
    })
    .build();

  const resp = await ss.post('', bundle);

  if (resp.isSuccess()) {
    console.log('Bundle created successfully');
  } else {
    console.log('Errors:');
    for (const msg of resp.getErrorMessages()) {
      console.log(` - ${msg}`);
    }
  }
}
```

---

## OAuth2Client

```typescript
import { OAuth2Client } from '@satusehat/integration-node';

const oauth2 = new OAuth2Client({
  clientId: process.env.SS_CLIENT_ID,
  clientSecret: process.env.SS_CLIENT_SECRET,
  baseURL: 'https://api-satusehat.kemkes.go.id/oauth2/v1',
});

const token = await oauth2.getAccessToken();
```

---

## RateLimiter

```typescript
import { RateLimiter } from '@satusehat/integration-node';

const limiter = new RateLimiter({ rpm: 60, burst: 10 });

for (const patient of patients) {
  await limiter.wait();
  const resp = await ss.post('Patient', patient);
}
```
