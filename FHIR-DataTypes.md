# FHIR DataTypes

Package: `@satusehat/integration-node`

All DataTypes are TypeScript classes with `toJSON()` method returning FHIR JSON (nil values excluded).

---

## Identity & Person

### Identifier
```typescript
import { Identifier, CodeableConcept, Period, Reference } from '@satusehat/integration-node';

const identifier = new Identifier({
  system: 'http://sys-ids.kemkes.go.id/nik',
  value: '3312345678901234',
  use: 'official',
  type: new CodeableConcept({ text: 'NIK' }),
  period: new Period({ start: '2020-01-01T00:00:00+00:00' }),
  assigner: new Reference({ reference: 'Organization/123' }),
});
// toJSON(): {"system":"...","value":"3312345678901234","use":"official","type":{"coding":[],"text":"NIK"},"period":{"start":"2020-01-01T00:00:00+00:00"},"assigner":{"reference":"Organization/123"}}
```

### HumanName
```typescript
import { HumanName } from '@satusehat/integration-node';

const name = new HumanName({
  use: 'official',
  family: 'Doe',
  given: ['John', 'Michael'],
  prefix: ['Dr.'],
  suffix: ['SpPD'],
});
// toJSON(): {"use":"official","family":"Doe","given":["John","Michael"],"prefix":["Dr."],"suffix":["SpPD"]}
```

### Address
```typescript
import { Address } from '@satusehat/integration-node';

const address = new Address({
  use: 'home', type: 'physical',
  line: ['Jl. Sudirman No. 123'],
  city: 'Jakarta', district: 'Menteng',
  postalCode: '10310', country: 'ID',
});
```

### ContactPoint
```typescript
import { ContactPoint } from '@satusehat/integration-node';

const phone = new ContactPoint({
  system: 'phone',
  value: '+6281234567890',
  use: 'mobile',
});
```

---

## Coding & Concept

### Coding
```typescript
import { Coding } from '@satusehat/integration-node';

const gender = new Coding({
  system: 'http://hl7.org/fhir/administrative-gender',
  code: 'male', display: 'Male',
});
```

### CodeableConcept
```typescript
import { CodeableConcept, Coding } from '@satusehat/integration-node';

// Constructor with Coding
const gender = new CodeableConcept({
  coding: new Coding({
    system: 'http://hl7.org/fhir/administrative-gender',
    code: 'male', display: 'Male',
  }),
  text: 'Male',
});

// Fluent multiple codings
const conditionCode = new CodeableConcept()
  .addCoding(new Coding({
    system: 'http://terminology.kemkes.go.id/CodeSystem/clinical-term',
    code: 'A00.1', display: 'Cholera',
  }))
  .addCoding(new Coding({
    system: 'http://hl7.org/fhir/sid/icd-10',
    code: 'A00.1', display: 'Cholera',
  }))
  .setText('A00.1 - Cholera');
```

---

## Medical / Clinical

### Quantity
```typescript
import { Quantity } from '@satusehat/integration-node';

const quantity = new Quantity({
  value: 120.5, comparator: '>=',
  unit: 'mmHg',
  system: 'http://unitsofmeasure.org', code: 'mm[Hg]',
});
```

### Range, Ratio, Annotation
```typescript
import { Range, Quantity, Ratio, Annotation } from '@satusehat/integration-node';

const range = new Range({
  low: new Quantity({ value: 90, unit: 'mmHg' }),
  high: new Quantity({ value: 140, unit: 'mmHg' }),
});

const ratio = new Ratio({
  numerator: new Quantity({ value: 1, unit: 'tab' }),
  denominator: new Quantity({ value: 1, unit: 'day' }),
});

const note = new Annotation({
  authorString: 'Dr. Smith',
  text: 'Patient shows improvement',
  time: '2024-01-15T10:30:00+00:00',
});
```

---

## Temporal

### Period
```typescript
import { Period } from '@satusehat/integration-node';

const period = new Period({
  start: '2024-01-01T00:00:00+00:00',
  end: '2024-12-31T23:59:59+00:00',
});
```

---

## Document / Content

### Narrative
```typescript
import { Narrative } from '@satusehat/integration-node';

const narrative = new Narrative({
  status: 'generated',
  div: '<div xmlns="http://www.w3.org/1999/xhtml"><p>Patient in stable condition.</p></div>',
});
```

### Attachment
```typescript
import { Attachment } from '@satusehat/integration-node';

const attachment = new Attachment({
  contentType: 'application/pdf',
  language: 'id-ID',
  data: Buffer.from(pdfContent).toString('base64'),
  title: 'Lab Results',
  creation: '2024-01-15T10:00:00+00:00',
});
```

---

## Reference & Infrastructure

### Reference
```typescript
import { Reference } from '@satusehat/integration-node';

const ref = new Reference({
  reference: 'Patient/abc-123-uuid',
  display: 'John Doe',
});
// toJSON(): {"reference":"Patient/abc-123-uuid","display":"John Doe"}
```

### Extension
```typescript
import { Extension } from '@satusehat/integration-node';

const ext = new Extension({
  url: 'http://hl7.org/fhir/StructureDefinition/patient-nationality',
  valueString: 'Indonesia',
});
```

### Money
```typescript
import { Money } from '@satusehat/integration-node';

const amount = new Money({ value: 150000.00, currency: 'IDR' });
// toJSON(): {"value":150000.00,"currency":"IDR"}
```

---

## All 32 DataType Classes

| # | Class | Description |
|---|-------|-------------|
| 1 | `DataType` | Abstract base; toJSON(), nil filtering |
| 2 | `Identifier` | Identifier with system/value |
| 3 | `HumanName` | Person name |
| 4 | `Address` | FHIR Address |
| 5 | `ContactPoint` | Phone/email/fax |
| 6 | `CodeableConcept` | Coding array + text |
| 7 | `Coding` | system, code, display |
| 8 | `Reference` | Reference to another resource |
| 9 | `Period` | Start/end time period |
| 10 | `Quantity` | Numeric value with unit |
| 11 | `SimpleQuantity` | UCUM-constrained Quantity |
| 12 | `Range` | Low/high range |
| 13 | `Ratio` | Numerator/denominator |
| 14 | `Age` | Age quantity |
| 15 | `Duration` | Duration quantity |
| 16 | `Distance` | Distance quantity |
| 17 | `Count` | Count quantity |
| 18 | `Money` | Monetary amount |
| 19 | `Narrative` | XHTML narrative |
| 20 | `Annotation` | Clinical annotation |
| 21 | `Attachment` | Content attachment |
| 22 | `Signature` | Digital signature |
| 23 | `Dosage` | Medication dosage instructions |
| 24 | `DosageDoseAndRate` | Dosage dose and rate |
| 25 | `Timing` | Event timing schedule |
| 26 | `TimingRepeat` | Repeat timing pattern |
| 27 | `Extension` | FHIR extension wrapper |
| 28 | `RelatedArtifact` | Related resource artifact |
| 29 | `Expression` | Clinical expression |
| 30 | `TriggerDefinition` | Event trigger |
| 31 | `ParameterDefinition` | Parameter definition |
| 32 | `DataRequirement` | Data requirements for queries |
