# Features (Node.js)

![Node.js 18+](https://img.shields.io/badge/Node.js-18%2B-339933?style=flat-square&logo=node.js&logoColor=white)
![TypeScript 5.0+](https://img.shields.io/badge/TypeScript-5.0%2B-3178C6?style=flat-square&logo=typescript&logoColor=white)
![FHIR R4](https://img.shields.io/badge/FHIR-R4-0077B6?style=flat-square)
![MIT](https://img.shields.io/badge/MIT-License-4ECDC4?style=flat-square)

---

## v1.0.0 Highlights

v1.0.0 is a **ground-up design** of the library's core API layer, built on three pillars:

1. **Typed DataTypes** — 32 immutable FHIR primitive classes (`Identifier`, `CodeableConcept`, `Reference`, etc.) with `toArray()`, typed setters, and automatic null/empty filtering.
2. **Fluent PayloadBuilders** — 38 builder classes with a polymorphic setter API for composing FHIR resource payloads step-by-step.
3. **Structured HTTP Layer** — `SSRequest` (HTTP client with retry/backoff) and `SSResponse` (parsed response wrapper) that eliminate raw object handling.

---

## Architecture Overview

```
DataType classes            PayloadBuilder              SSRequest                Satu Sehat API
───────────────────        ────────────────            ───────────────         ──────────────
Identifier                  new PatientBuilder()          ss.post('Patient',        POST /fhir-r4/v1/Patient
HumanName  .addIdentifier(  .addName(...)              response.isSuccess()       GET /fhir-r4/v1/Patient/{id}
CodeableConcept  official)  .setGender('male')        response.getResourceId()   PUT /fhir-r4/v1/Patient/{id}
Reference                   .setBirthDate('...')                          DELETE /fhir-r4/v1/Patient/{id}
Period                      .setActive(true)                                   (auto-retry on 401/429/5xx)
Quantity                    .build()                                                    OAuth2 Token
Range                       + 37 more builders                                 auto-refresh on expiry
Ratio                        auto-refresh token on 401                          managed by OAuth2Client
Dosage                       exponential backoff (2^n sec, cap 60s)
...                          maxRetries: configurable (default 5)
```

---

## Package Components

### DataType Classes — 32 types

Module path: `satusehat-integration-node`

All DataTypes extend a base `DataType` class with `toJSON()` output and typed setters.

| # | Class | Description |
|---|-------|-------------|
| 1 | DataType | Abstract base; toJSON(), typed setters |
| 2 | Address | FHIR Address type |
| 3 | Age | Age quantity (extends Quantity) |
| 4 | Annotation | Clinical annotation/comment |
| 5 | Attachment | Content attachment |
| 6 | CodeableConcept | Coding array + text |
| 7 | Coding | system, code, display |
| 8 | ContactPoint | Phone/email/fax |
| 9 | Count | Count quantity (extends Quantity) |
| 10 | DataRequirement | Data requirements for queries |
| 11 | Distance | Distance quantity (extends Quantity) |
| 12 | Dosage | Medication dosage instructions |
| 13 | DosageDoseAndRate | Dosage dose and rate |
| 14 | Duration | Duration quantity (extends Quantity) |
| 15 | Expression | Clinical expression |
| 16 | Extension | FHIR extension wrapper |
| 17 | HumanName | Person name |
| 18 | Identifier | Identifier with system/value |
| 19 | Money | Monetary amount |
| 20 | Narrative | XHTML narrative |
| 21 | ParameterDefinition | Parameter definition |
| 22 | Period | Start/end time period |
| 23 | Quantity | Numeric value with unit |
| 24 | Range | Low/high range |
| 25 | Ratio | Numerator/denominator |
| 26 | Reference | Reference to another resource |
| 27 | RelatedArtifact | Related resource artifact |
| 28 | Signature | Digital signature |
| 29 | SimpleQuantity | Quantity with UCUM constraint |
| 30 | Timing | Event timing schedule |
| 31 | TimingRepeat | Repeat timing pattern |
| 32 | TriggerDefinition | Event trigger |

### Base DataType class:

```typescript
// satusehat-integration-node/src/datatype/DataType.ts
export abstract class DataType {
  // toJSON returns the FHIR-compatible JSON representation
  toJSON(): Record<string, unknown>;

  // Typed setters for type coercion
  bool(v: boolean): void;
  str(v: string): void;
  int(v: number): void;
  float(v: number): void;
  dt(v: Date): void;
}
```

### PayloadBuilder Classes — 38 builders

All 38 resources support the fluent PayloadBuilder API.

| # | Class | Resource Type | Key Methods |
|---|-------|--------------|-------------|
| 1 | PayloadBuilderOrganization | Organization | setName(), setType(), addAddress(), addTelecom() |
| 2 | PayloadBuilderLocation | Location | setStatus(), setName(), setMode(), setManagingOrganization() |
| 3 | PayloadBuilderPractitioner | Practitioner | setIdentifier(), setActive(), addName() |
| 4 | PayloadBuilderPractitionerRole | PractitionerRole | setPractitioner(), setOrganization(), setStatus(), addSpecialty() |
| 5 | PayloadBuilderPatient | Patient | setNik(), setName(), setGender(), setBirthDate(), setMaritalStatus(), addAddress() |
| 6 | PayloadBuilderEncounter | Encounter | setStatus(), setClass(), setPatient(), setParticipant(), addDiagnosis() |
| 7 | PayloadBuilderCondition | Condition | setClinicalStatus(), setCode(), setSubject(), setEncounter(), addEvidence() |
| 8 | PayloadBuilderObservation | Observation | setStatus(), setCode(), setSubject(), setValue(), setComponent() |
| 9 | PayloadBuilderProcedure | Procedure | setStatus(), setCode(), setSubject(), setEncounter(), setPerformed() |
| 10 | PayloadBuilderMedicationRequest | MedicationRequest | setStatus(), setIntent(), setMedication(), setSubject(), setDosageInstruction() |
| 11 | PayloadBuilderBundle | Bundle | setType(), addEntry(), addPatientEntry(), addEncounterEntry() |
| 12 | PayloadBuilderCarePlan | CarePlan | setStatus(), setIntent(), setSubject(), setAuthor(), addActivity() |
| 13 | PayloadBuilderComposition | Composition | setStatus(), setType(), setSubject(), setAuthor(), addSection() |
| 14 | PayloadBuilderClinicalImpression | ClinicalImpression | setStatus(), setSubject(), setEncounter(), setAssessor(), addFinding() |
| 15 | PayloadBuilderGoal | Goal | setLifecycleStatus(), setDescription(), setSubject(), setStartDate() |
| 16 | PayloadBuilderNutritionOrder | NutritionOrder | setStatus(), setSubject(), setDateTime(), setOralDiet() |
| 17 | PayloadBuilderAllergyIntolerance | AllergyIntolerance | setClinicalStatus(), setCode(), setPatient(), setReaction() |
| 18 | PayloadBuilderDevice | Device | setUdiCarrier(), setStatus(), setType(), setPatient() |
| 19 | PayloadBuilderDiagnosticReport | DiagnosticReport | setStatus(), setCode(), setSubject(), addResult() |
| 20 | PayloadBuilderDocumentReference | DocumentReference | setStatus(), setType(), setSubject(), setContent() |
| 21 | PayloadBuilderEpisodeOfCare | EpisodeOfCare | setStatus(), setType(), setPatient(), setManagingOrganization() |
| 22 | PayloadBuilderFamilyMemberHistory | FamilyMemberHistory | setStatus(), setPatient(), addCondition() |
| 23 | PayloadBuilderGenomicStudy | GenomicStudy | setStatus(), setType(), setSubject(), addAnalyzer() |
| 24 | PayloadBuilderGroup | Group | setType(), setName(), addMember() |
| 25 | PayloadBuilderImmunization | Immunization | setStatus(), setVaccineCode(), setPatient(), setOccurrenceDateTime() |
| 26 | PayloadBuilderMedication | Medication | setCode(), setStatus(), setForm() |
| 27 | PayloadBuilderMedicationAdministration | MedicationAdministration | setStatus(), setMedication(), setSubject(), setEffective() |
| 28 | PayloadBuilderMedicationDispense | MedicationDispense | setStatus(), setMedication(), setSubject(), setWhenHandedOver() |
| 29 | PayloadBuilderMedicationStatement | MedicationStatement | setStatus(), setMedication(), setSubject(), setEffective() |
| 30 | PayloadBuilderMolecularSequence | MolecularSequence | setType(), setPatient(), setSeqQuantity() |
| 31 | PayloadBuilderQuestionnaireResponse | QuestionnaireResponse | setStatus(), setSubject(), addItem() |
| 32 | PayloadBuilderRelatedPerson | RelatedPerson | setActive(), setPatient(), addName(), addTelecom() |
| 33 | PayloadBuilderRiskAssessment | RiskAssessment | setStatus(), setSubject(), addPrediction() |
| 34 | PayloadBuilderServiceRequest | ServiceRequest | setStatus(), setIntent(), setCode(), setSubject() |
| 35 | PayloadBuilderSpecimen | Specimen | setType(), setSubject(), addCollection() |
| 36 | PayloadBuilderSubstance | Substance | setCode(), setDescription(), addIngredient() |
| 37 | PayloadBuilderTask | Task | setStatus(), setIntent(), setDescription(), setOwner() |
| 38 | PayloadBuilderAccount | Account | setStatus(), setType(), setName(), addBalance() |

### SSRequest HTTP Client

```typescript
export interface SSRequestOptions {
  maxRetries?: number;    // default: 5
  timeout?: number;       // default: 30000ms
  verify?: boolean;       // SSL verification
}

export class SSRequest {
  constructor(oauth2: OAuth2Client, options?: SSRequestOptions);

  async get(resourcePath: string, id?: string, options?: { params?: Record<string, string> }): Promise<SSResponse>;
  async post(resourcePath: string, payload: Record<string, unknown>): Promise<SSResponse>;
  async put(resourcePath: string, payload: Record<string, unknown>): Promise<SSResponse>;
  async delete(resourcePath: string): Promise<SSResponse>;
}
```

### SSResponse Wrapper

```typescript
export class SSResponse {
  isSuccess(): boolean;
  isError(): boolean;
  getHttpCode(): number;
  getBody(): Record<string, unknown>;
  getResourceId(): string | null;
  getErrorMessages(): string[];
}
```

---

## OAuth & Auth

| Feature | Status | Notes |
|---------|--------|-------|
| OAuth2 auto token management | ✅ | Token resolved on every request |
| KYC SATUSEHAT Centang Biru | ✅ | Via `KYC` class |
| Token persistence (database) | ✅ | Stored in DB, refreshed on expiry |
| Auto token refresh | ✅ | On 401 response, handled by SSRequest |

---

## FHIR Resources — 38 resources

All 38 resources supported via PayloadBuilder (fluent API).

### Vital Signs (Observation)

- Blood Pressure (Systolic/Diastolic) — LOINC `85354-9`
- Heart Rate — LOINC `8867-4`
- Temperature — LOINC `8310-5`
- SpO2 — LOINC `2708-6`
- Respiratory Rate — LOINC `9279-1`

---

## Terminology

| Feature | Status | Notes |
|---------|--------|-------|
| ICD-10 (Diagnosis) | ✅ | 18,547 codes via seeder |
| ICD-9CM (Procedure) | 🔲 | — |
| KFA v2 API | ✅ | Via `KFA` class |
| LOINC (Lab & Radiology) | 🔲 | — |
| SNOMED-CT | 🔲 | — |
| Kode Wilayah Indonesia | ✅ | 91,592 entries via seeder |

---

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-08-29 | Initial release: DataType (32 classes), SSRequest, SSResponse, PayloadBuilder (38 classes) |
| 0.x.x | TBD | Early development versions |
