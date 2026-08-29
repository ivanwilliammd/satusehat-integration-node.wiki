# Usage (Node.js)

## 1. Installation & Setup

```bash
npm install satusehat-integration-node
```

## 2. Environment Configuration

```env
SATUSEHAT_ENV=DEV  # DEV | STAGING | PROD
SATUSEHAT_CLIENT_ID=your_client_id
SATUSEHAT_CLIENT_SECRET=your_client_secret
SATUSEHAT_ORGANIZATION_ID=your_org_id
```

## 3. v1.0.0 Usage Pattern (Recommended)

### Full Example: Create Patient

```typescript
import 'dotenv/config';
import {
  OAuth2Client,
  SSRequest,
  Identifier,
  HumanName,
  PayloadBuilderPatient,
} from 'satusehat-integration-node';

async function main() {
  // 1. Initialize OAuth2 client
  const oauth2 = new OAuth2Client({
    clientId: process.env.SATUSEHAT_CLIENT_ID!,
    clientSecret: process.env.SATUSEHAT_CLIENT_SECRET!,
    organizationId: process.env.SATUSEHAT_ORGANIZATION_ID!,
    environment: (process.env.SATUSEHAT_ENV as 'DEV' | 'STAGING' | 'PROD') || 'DEV',
  });

  // 2. Initialize HTTP client
  const ss = new SSRequest(oauth2, {
    maxRetries: 5,
  });

  // 3. Build a Patient using PayloadBuilder
  const patient = new PayloadBuilderPatient()
    .addIdentifier(
      new Identifier({
        system: 'http://sys-ids.kemkes.go.id/nik',
        value: '3312345678901234',
        use: 'official',
      })
    )
    .addName(
      new HumanName({
        family: 'Sitorus',
        given: ['John', 'Michael'],
        use: 'official',
      })
    )
    .setGender('male')
    .setBirthDate('1990-08-15')
    .setActive(true)
    .build();

  // 4. POST to Satu Sehat
  const response = await ss.post('Patient', patient);

  // 5. Handle response
  if (response.isSuccess()) {
    const patientId = response.getResourceId();
    console.log(`Patient created: ${patientId}`);
  } else {
    for (const msg of response.getErrorMessages()) {
      console.log(`Error: ${msg}`);
    }
  }
}

main();
```

### GET by ID

```typescript
const response = await ss.get('Patient', 'abc-123-uuid');

if (response.isSuccess()) {
  console.log('Patient:', response.getBody());
}
```

### Search Patients

```typescript
const response = await ss.get('Patient', undefined, {
  params: { name: 'Sitorus' },
});
```

### PUT (Update)

```typescript
const updated = new PayloadBuilderPatient()
  .setNik('3312345678901234')
  .setName('Sitorus', ['John'], 'official')
  .setGender('male')
  .setBirthDate('1990-08-15')
  .setActive(true)
  .build();

const response = await ss.put('Patient/abc-123-uuid', updated);
```

### DELETE

```typescript
const response = await ss.delete('Encounter/xyz-789');
```

## 4. Using Individual DataTypes Directly

```typescript
import {
  Identifier,
  HumanName,
  CodeableConcept,
  Coding,
  Quantity,
  Reference,
  Period,
} from 'satusehat-integration-node';

// Identifier
const identifier = new Identifier({
  system: 'http://sys-ids.kemkes.go.id/nik',
  value: '3312345678901234',
  use: 'official',
});

// HumanName
const name = new HumanName({
  family: 'Doe',
  given: ['John', 'Michael'],
  use: 'official',
  prefix: ['Dr.'],
  suffix: ['SpPD'],
});

// CodeableConcept with multiple codings
const conditionCode = new CodeableConcept()
  .addCoding(
    new Coding({
      system: 'http://terminology.kemkes.go.id/CodeSystem/clinical-term',
      code: 'A00.1',
      display: 'Cholera due to Vibrio cholerae 01, biovar eltor',
    })
  )
  .addCoding(
    new Coding({
      system: 'http://hl7.org/fhir/sid/icd-10',
      code: 'A00.1',
      display: 'Cholera due to Vibrio cholerae 01, biovar eltor',
    })
  )
  .setText('A00.1 - Cholera due to Vibrio cholerae')
  .toJSON();

// Quantity
const quantity = new Quantity({
  value: 120.5,
  comparator: '>=',
  unit: 'mmHg',
  system: 'http://unitsofmeasure.org',
  code: 'mm[Hg]',
});

// Reference
const ref = new Reference({
  reference: 'Patient/abc-123-uuid',
  display: 'John Doe',
});

// Period
const period = new Period({
  start: '2024-01-01T00:00:00Z',
  end: '2024-12-31T23:59:59Z',
});
```

## 5. Error Handling

```typescript
const response = await ss.post('Patient', patient);

if (response.isError()) {
  // Quick message extraction
  for (const msg of response.getErrorMessages()) {
    console.log(`Error: ${msg}`);
  }

  // Full body access
  const body = response.getBody();
  for (const issue of body.issue ?? []) {
    const severity = issue.severity;        // 'error', 'warning', 'information'
    const code = issue.code;                 // 'value', 'structure', 'required'
    const text = issue.details?.text;
    const expression = issue.expression?.[0];
    console.log(`[${severity}] ${text} (at ${expression})`);
  }
}
```

### Common Rule Patterns

| Rule | Path | Fix |
|------|------|-----|
| 10001 | `*` | Code not found in codesystem — use approved terminology |
| 10132 | `Composition.date` | Use format `YYYY-MM-DDThh:mm:ss+00:00`; dates cannot be future or before 2022-08-31 |
| 10117 | `Encounter.identifier` | Use `http://sys-ids.kemkes.go.id/asik/{org-id}` or `http://sys-ids.kemkes.go.id/sitb/{org-id}` |
| 10124 | `Encounter.serviceProvider` | Include a valid `serviceProvider` reference |
| 10134 | `Composition.title` | Text must not be empty |
| 10254 | `Claim.supportingInfo[*].sequence` | Integer must be sent as unquoted number |

## 6. OAuth2 Token

```typescript
const oauth2 = new OAuth2Client({ ... });
const token = await oauth2.getToken();
```

Token is automatically resolved and refreshed by `SSRequest` on every HTTP call. Manual token access is rarely needed.

## 7. Retry Behavior

SSRequest handles retries automatically:

| Status | Action | Strategy |
|--------|--------|---------|
| 401 Unauthorized | Refresh token, retry | Exponential backoff (2^n sec) |
| 429 Rate Limited | Retry | `Retry-After` header or exponential backoff |
| 5xx Server Error | Retry | Exponential backoff (2, 4, 8, 16, 32s) |
| 4xx Client Error | No retry | Return error immediately |

Cap: sleep is capped at 60 seconds. Max retries configurable via `maxRetries` option.
