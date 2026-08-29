# SATUSEHAT Integration Library — Wiki Home (Node.js)

**Node.js/TypeScript library for Satu Sehat FHIR R4 API integration.**

[![Node.js](https://img.shields.io/badge/Node.js-18+-339933?style=flat-square&logo=node.js&logoColor=white)](https://nodejs.org)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0+-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://typescriptlang.org)
[![FHIR R4](https://img.shields.io/badge/FHIR-R4-0077B6?style=flat-square)](https://hl7.org/fhir/R4)
[![MIT](https://img.shields.io/badge/License-MIT-green)](LICENSE)

---

## Quick Start

```bash
npm install @ivanwilliammd/satusehat-integration-node
```

```env
SATUSEHAT_ENV=DEV
SATUSEHAT_CLIENT_ID=your_client_id
SATUSEHAT_CLIENT_SECRET=your_client_secret
SATUSEHAT_ORGANIZATION_ID=your_org_id
```

```typescript
import {
  OAuth2Client,
  SSRequest,
  Identifier,
  HumanName,
  PayloadBuilderPatient,
} from 'satusehat-integration-node';

async function main() {
  // Initialize OAuth2 client
  const oauth2 = new OAuth2Client({
    clientId: process.env.SATUSEHAT_CLIENT_ID!,
    clientSecret: process.env.SATUSEHAT_CLIENT_SECRET!,
    organizationId: process.env.SATUSEHAT_ORGANIZATION_ID!,
    environment: 'DEV',
  });

  // Initialize HTTP client
  const ss = new SSRequest(oauth2);

  // Build a Patient using PayloadBuilder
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
        family: 'Doe',
        given: ['John', 'Michael'],
        use: 'official',
      })
    )
    .setGender('male')
    .setBirthDate('1990-01-15')
    .setActive(true)
    .build();

  // POST to Satu Sehat
  const response = await ss.post('Patient', patient);

  if (response.isSuccess()) {
    const patientId = response.getResourceId();
    console.log('Patient created:', patientId);
  } else {
    for (const msg of response.getErrorMessages()) {
      console.log('Error:', msg);
    }
  }
}

main();
```

---

## Documentation Map

| Page | Description |
|------|-------------|
| [Installation](Installation) | Requirements, npm install, config, env vars |
| [FHIR-Resources](FHIR-Resources) | All 38 FHIR resources, legacy vs Builder status |
| [FHIR-DataTypes](FHIR-DataTypes) | All 31 DataType classes with properties |
| [PayloadBuilder](PayloadBuilder) | All 38 PayloadBuilder classes, fluent API |
| [SSRequest-SSResponse](SSRequest-SSResponse) | HTTP methods, response parsing, retry logic |
| [Error-Handling](Error-Handling) | Error types, OperationOutcome parsing |
| [Validation-Rule-Numbers](Validation-Rule-Numbers) | Full Rule Number index from kamus validasi |
| [Onboarding](Onboarding) | Satu Sehat developer account setup |
| [Usage](Usage) | OAuth, Patient, Encounter, Bundle examples |
| [Features](Features) | Full feature matrix, version history |

---

## Architecture Overview

```
satusehat-integration-node/
├── src/
│   ├── oauth2-client.ts    # OAuth2 token management
│   ├── ss-request.ts      # HTTP client (get/post/put/delete)
│   ├── ss-response.ts     # Response wrapper (isSuccess, getResourceId, getErrorMessages)
│   ├── datatype/          # 31 FHIR primitive/complex types
│   │   ├── DataType.ts    # Base: toArray(), typed setters
│   │   ├── CodeableConcept.ts
│   │   ├── Coding.ts
│   │   ├── Identifier.ts
│   │   ├── Reference.ts
│   │   ├── Period.ts
│   │   ├── HumanName.ts
│   │   └── ... (25 more)
│   ├── builder/           # 38 resource payload builders
│   │   ├── Builder.ts     # Base: set(), push(), merge(), build()
│   │   ├── PatientBuilder.ts
│   │   ├── EncounterBuilder.ts
│   │   ├── ObservationBuilder.ts
│   │   └── ... (34 more)
│   └── error/
│       ├── FHIRError.ts
│       └── OAuth2Error.ts
```

---

## Package Versions

- **Node.js**: 18+
- **TypeScript**: 5.0+
- **FHIR**: R4
- **Satu Sehat Platform**: v3 (FHIR Store v2)
