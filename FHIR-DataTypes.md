# FHIR data types

**Bahasa / Language:** [English](#english) · [Bahasa Indonesia](#bahasa-indonesia)

---

## English

33 data type classes in one module, `src/datatype/datatypes.ts`. They exist so a payload field can be
built from parts instead of a hand-written object.

### Conventions

- `DataType` is an **interface** with a single method, `toArray()`, not an abstract class. Any object that
  implements `toArray()` can be nested inside another data type or a builder.
- **Empty values are dropped.** A field set to `null`, `undefined`, or `''` never reaches the payload; an
  empty array is dropped too.
- **Nested types are converted recursively**, so `CodeableConcept` containing `Coding` objects produces
  plain JSON at every level.
- **No validation.** `Reference` will happily hold `Patient/` with no id; the server is the judge.
- `Age`, `Distance`, `Duration`, `Count`, and `SimpleQuantity` extend `Quantity`; the difference is intent,
  not shape.

| # | Class | Fields |
|---|---|---|
| 1 | `Identifier` | system + value, `use`, `type`, `period`, `assigner` |
| 2 | `HumanName` | family, given, prefix, suffix, `use` |
| 3 | `Address` | line, city, district, state, postalCode, country |
| 4 | `ContactPoint` | system, value, use, rank |
| 5 | `Coding` | system, code, display, version |
| 6 | `CodeableConcept` | Coding array + text |
| 7 | `Reference` | reference, type, identifier, display |
| 8 | `Period` | start / end |
| 9 | `Quantity` | value, comparator, unit, system, code |
| 10 | `Age` | Quantity used for an age |
| 11 | `Distance` | Quantity used for a distance |
| 12 | `Duration` | Quantity with a time unit |
| 13 | `Count` | Quantity used for a count |
| 14 | `SimpleQuantity` | Quantity without comparator |
| 15 | `Annotation` | author, time, text |
| 16 | `Attachment` | contentType, data, url, title |
| 17 | `Money` | value + currency |
| 18 | `Narrative` | status + div (XHTML) |
| 19 | `Range` | low / high (Quantity) |
| 20 | `Ratio` | numerator / denominator |
| 21 | `Signature` | type, when, who, data |
| 22 | `TimingRepeat` | bounds, count, duration, frequency, period |
| 23 | `Timing` | event, repeat, code |
| 24 | `DosageDoseAndRate` | type, dose, rate |
| 25 | `Dosage` | timing, route, doseAndRate |
| 26 | `DataRequirement` | type, profile, subject, codeFilter |
| 27 | `Expression` | language, expression, description |
| 28 | `Extension` | url + value[x] |
| 29 | `ParameterDefinition` | name, type, min, max |
| 30 | `RelatedArtifact` | type, label, url, document |
| 31 | `TriggerDefinition` | type, name, timing, condition |
| 32 | `SampledData` | origin, period, dimensions, data |
| 33 | `ParameterComponent` | name + value[x] |

### Which one to reach for

| need | type |
|---|---|
| identity (NIK, IHS, passport) | `Identifier` |
| a coded value (diagnosis, LOINC) | `CodeableConcept` + `Coding` |
| a measured value with a unit | `Quantity` or `SimpleQuantity` |
| a pointer to another resource | `Reference` |
| a date or a span of time | `Period`, `Timing`, `Duration` |
| free text with an author | `Annotation`, `Narrative` |

---

## Bahasa Indonesia

33 kelas tipe data dalam satu modul, `src/datatype/datatypes.ts`. Keberadaannya supaya sebuah field
payload bisa disusun dari bagian-bagian, bukan objek yang ditulis tangan.

### Kebiasaan yang berlaku

- `DataType` adalah **interface** dengan satu metode, `toArray()`, bukan kelas abstrak. Objek apa pun yang
  mengimplementasikan `toArray()` bisa disarangkan di dalam tipe data lain atau di dalam builder.
- **Nilai kosong dibuang.** Field yang diisi `null`, `undefined`, atau `''` tidak pernah sampai ke
  payload; array kosong juga dibuang.
- **Tipe bersarang dikonversi rekursif**, jadi `CodeableConcept` yang berisi objek `Coding` menghasilkan
  JSON biasa di setiap tingkat.
- **Tanpa validasi.** `Reference` akan menerima `Patient/` tanpa id; server yang menilai.
- `Age`, `Distance`, `Duration`, `Count`, dan `SimpleQuantity` mewarisi `Quantity`; bedanya niat, bukan
  bentuk.

| # | Kelas | Field |
|---|---|---|
| 1 | `Identifier` | system + value, `use`, `type`, `period`, `assigner` |
| 2 | `HumanName` | family, given, prefix, suffix, `use` |
| 3 | `Address` | line, city, district, state, postalCode, country |
| 4 | `ContactPoint` | system, value, use, rank |
| 5 | `Coding` | system, code, display, version |
| 6 | `CodeableConcept` | Coding array + text |
| 7 | `Reference` | reference, type, identifier, display |
| 8 | `Period` | start / end |
| 9 | `Quantity` | value, comparator, unit, system, code |
| 10 | `Age` | Quantity used for an age |
| 11 | `Distance` | Quantity used for a distance |
| 12 | `Duration` | Quantity with a time unit |
| 13 | `Count` | Quantity used for a count |
| 14 | `SimpleQuantity` | Quantity without comparator |
| 15 | `Annotation` | author, time, text |
| 16 | `Attachment` | contentType, data, url, title |
| 17 | `Money` | value + currency |
| 18 | `Narrative` | status + div (XHTML) |
| 19 | `Range` | low / high (Quantity) |
| 20 | `Ratio` | numerator / denominator |
| 21 | `Signature` | type, when, who, data |
| 22 | `TimingRepeat` | bounds, count, duration, frequency, period |
| 23 | `Timing` | event, repeat, code |
| 24 | `DosageDoseAndRate` | type, dose, rate |
| 25 | `Dosage` | timing, route, doseAndRate |
| 26 | `DataRequirement` | type, profile, subject, codeFilter |
| 27 | `Expression` | language, expression, description |
| 28 | `Extension` | url + value[x] |
| 29 | `ParameterDefinition` | name, type, min, max |
| 30 | `RelatedArtifact` | type, label, url, document |
| 31 | `TriggerDefinition` | type, name, timing, condition |
| 32 | `SampledData` | origin, period, dimensions, data |
| 33 | `ParameterComponent` | name + value[x] |

### Kapan memakai yang mana

| kebutuhan | tipe |
|---|---|
| identitas (NIK, IHS, paspor) | `Identifier` |
| nilai berkode (diagnosis, LOINC) | `CodeableConcept` + `Coding` |
| nilai terukur dengan satuan | `Quantity` atau `SimpleQuantity` |
| penunjuk ke resource lain | `Reference` |
| tanggal atau rentang waktu | `Period`, `Timing`, `Duration` |
| teks bebas dengan penulis | `Annotation`, `Narrative` |

---

## Examples

### Identity & Person

#### Identifier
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

#### HumanName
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

#### Address
```typescript
import { Address } from '@satusehat/integration-node';

const address = new Address({
  use: 'home', type: 'physical',
  line: ['Jl. Sudirman No. 123'],
  city: 'Jakarta', district: 'Menteng',
  postalCode: '10310', country: 'ID',
});
```

#### ContactPoint
```typescript
import { ContactPoint } from '@satusehat/integration-node';

const phone = new ContactPoint({
  system: 'phone',
  value: '+6281234567890',
  use: 'mobile',
});
```

---

### Coding & Concept

#### Coding
```typescript
import { Coding } from '@satusehat/integration-node';

const gender = new Coding({
  system: 'http://hl7.org/fhir/administrative-gender',
  code: 'male', display: 'Male',
});
```

#### CodeableConcept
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

### Medical / Clinical

#### Quantity
```typescript
import { Quantity } from '@satusehat/integration-node';

const quantity = new Quantity({
  value: 120.5, comparator: '>=',
  unit: 'mmHg',
  system: 'http://unitsofmeasure.org', code: 'mm[Hg]',
});
```

#### Range, Ratio, Annotation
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

### Temporal

#### Period
```typescript
import { Period } from '@satusehat/integration-node';

const period = new Period({
  start: '2024-01-01T00:00:00+00:00',
  end: '2024-12-31T23:59:59+00:00',
});
```

---

### Document / Content

#### Narrative
```typescript
import { Narrative } from '@satusehat/integration-node';

const narrative = new Narrative({
  status: 'generated',
  div: '<div xmlns="http://www.w3.org/1999/xhtml"><p>Patient in stable condition.</p></div>',
});
```

#### Attachment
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

### Reference & Infrastructure

#### Reference
```typescript
import { Reference } from '@satusehat/integration-node';

const ref = new Reference({
  reference: 'Patient/abc-123-uuid',
  display: 'John Doe',
});
// toJSON(): {"reference":"Patient/abc-123-uuid","display":"John Doe"}
```

#### Extension
```typescript
import { Extension } from '@satusehat/integration-node';

const ext = new Extension({
  url: 'http://hl7.org/fhir/StructureDefinition/patient-nationality',
  valueString: 'Indonesia',
});
```

#### Money
```typescript
import { Money } from '@satusehat/integration-node';

const amount = new Money({ value: 150000.00, currency: 'IDR' });
// toJSON(): {"value":150000.00,"currency":"IDR"}
```

---
