# PayloadBuilder

**Bahasa / Language:** [English](#english) · [Bahasa Indonesia](#bahasa-indonesia)

---

## English

A builder is a fluent object that assembles one FHIR resource. `build()` returns plain JSON with empty
values removed, so what you send is what you set — nothing is filled in silently.

```typescript
import { PayloadBuilderPatient, Identifier, HumanName } from '@ivanwilliammd/satusehat-integration';

const patient = new PayloadBuilderPatient()
  .addIdentifier(new Identifier({ system: 'http://sys-ids.kemkes.go.id/nik', value: '3312345678901234', use: 'official' }))
  .addName(new HumanName({ family: 'Sitorus', given: ['John'], use: 'official' }))
  .setGender('male')
  .setBirthDate('1990-08-15')
  .setActive(true)
  .build();
```

### Conventions

- **141 builders** — one per FHIR resource, named `<Resource>Builder` (see the index below).
- **Setters return `this`**, so calls chain; `build()` is the only method that produces a payload.
- **Empty values are dropped.** A setter called with `undefined` or `''` leaves no trace in the JSON,
  which is why a required field can be missing from a payload that "looked complete" in code.
- **Data types are objects, not strings.** `Identifier`, `HumanName`, `CodeableConcept`, `Reference`,
  `Coding`, `Quantity`, `Period` live in `src/datatype/datatypes.ts` (33 classes). Passing a plain object
  works in TypeScript only through `as any` and skips the shape checks.
- **No validation.** A builder never rejects input; the server decides. Use `SSValidationError` to read
  the answer, and the local validator if you want to catch it before the network.
- **Seven builders target resources that do not exist in FHIR R4** (`BillingStatus`,
  `ChargeItemResponse`, `GenomicStudy`, `ImagingManifest`, `ImagingSelection`, `PurificationDecision`,
  `ResourceGuide`). They are kept for callers that already use them and are marked `not in R4` in the
  index; a FHIR R4 server rejects those payloads.

### Builders versus the legacy facade

`PatientBuilder` is an alias for the same class as `PayloadBuilderPatient`, kept so older code keeps
compiling. New code should use the `PayloadBuilder*` name.

---

## Bahasa Indonesia

Builder adalah objek fluent yang menyusun satu resource FHIR. `build()` mengembalikan JSON biasa dengan
nilai kosong dibuang, jadi yang terkirim adalah yang Anda set — tidak ada yang diisi diam-diam.

```typescript
import { PayloadBuilderPatient, Identifier, HumanName } from '@ivanwilliammd/satusehat-integration';

const patient = new PayloadBuilderPatient()
  .addIdentifier(new Identifier({ system: 'http://sys-ids.kemkes.go.id/nik', value: '3312345678901234', use: 'official' }))
  .addName(new HumanName({ family: 'Sitorus', given: ['John'], use: 'official' }))
  .setGender('male')
  .setBirthDate('1990-08-15')
  .setActive(true)
  .build();
```

### Kebiasaan yang berlaku

- **141 builder** — satu per resource FHIR, dinamai `<Resource>Builder` (lihat indeks di bawah).
- **Setter mengembalikan `this`**, jadi bisa dirangkai; `build()` satu-satunya metode yang menghasilkan
  payload.
- **Nilai kosong dibuang.** Setter yang dipanggil dengan `undefined` atau `''` tidak meninggalkan jejak
  di JSON — karena itu field wajib bisa hilang dari payload yang "terlihat lengkap" di kode.
- **Tipe data berupa objek, bukan string.** `Identifier`, `HumanName`, `CodeableConcept`, `Reference`,
  `Coding`, `Quantity`, `Period` ada di `src/datatype/datatypes.ts` (33 kelas). Melewatkan objek biasa
  hanya bisa lewat `as any` di TypeScript dan melewati pemeriksaan bentuk.
- **Tanpa validasi.** Builder tidak pernah menolak input; server yang memutuskan. Pakai
  `SSValidationError` untuk membaca jawabannya, dan validator lokal bila ingin menangkapnya sebelum
  jaringan.
- **Tujuh builder menyasar resource yang tidak ada di FHIR R4** (`BillingStatus`, `ChargeItemResponse`,
  `GenomicStudy`, `ImagingManifest`, `ImagingSelection`, `PurificationDecision`, `ResourceGuide`).
  Dipertahankan untuk pemanggil lama dan ditandai `not in R4` di indeks; server FHIR R4 akan menolak
  payload itu.

### Builder dan fasad lama

`PatientBuilder` adalah alias untuk kelas yang sama dengan `PayloadBuilderPatient`, dipertahankan agar
kode lama tetap terkompilasi. Kode baru sebaiknya memakai nama `PayloadBuilder*`.

---

## Builder index

| # | Resource | Builder | Spec |
|---|---|---|---|
| 1 | Account | `AccountBuilder` | [R4 spec](https://hl7.org/fhir/R4/account.html) |
| 2 | ActivityDefinition | `ActivityDefinitionBuilder` | [R4 spec](https://hl7.org/fhir/R4/activitydefinition.html) |
| 3 | AdverseEvent | `AdverseEventBuilder` | [R4 spec](https://hl7.org/fhir/R4/adverseevent.html) |
| 4 | AllergyIntolerance | `AllergyIntoleranceBuilder` | [R4 spec](https://hl7.org/fhir/R4/allergyintolerance.html) |
| 5 | Appointment | `AppointmentBuilder` | [R4 spec](https://hl7.org/fhir/R4/appointment.html) |
| 6 | AppointmentResponse | `AppointmentResponseBuilder` | [R4 spec](https://hl7.org/fhir/R4/appointmentresponse.html) |
| 7 | AuditEvent | `AuditEventBuilder` | [R4 spec](https://hl7.org/fhir/R4/auditevent.html) |
| 8 | Basic | `BasicBuilder` | [R4 spec](https://hl7.org/fhir/R4/basic.html) |
| 9 | BillingStatus | `BillingStatusBuilder` | **not in R4** |
| 10 | Binary | `BinaryBuilder` | [R4 spec](https://hl7.org/fhir/R4/binary.html) |
| 11 | BiologicallyDerivedProduct | `BiologicallyDerivedProductBuilder` | [R4 spec](https://hl7.org/fhir/R4/biologicallyderivedproduct.html) |
| 12 | BodyStructure | `BodyStructureBuilder` | [R4 spec](https://hl7.org/fhir/R4/bodystructure.html) |
| 13 | Bundle | `BundleBuilder` | [R4 spec](https://hl7.org/fhir/R4/bundle.html) |
| 14 | CapabilityStatement | `CapabilityStatementBuilder` | [R4 spec](https://hl7.org/fhir/R4/capabilitystatement.html) |
| 15 | CarePlan | `CarePlanBuilder` | [R4 spec](https://hl7.org/fhir/R4/careplan.html) |
| 16 | CareTeam | `CareTeamBuilder` | [R4 spec](https://hl7.org/fhir/R4/careteam.html) |
| 17 | CatalogEntry | `CatalogEntryBuilder` | [R4 spec](https://hl7.org/fhir/R4/catalogentry.html) |
| 18 | ChargeItem | `ChargeItemBuilder` | [R4 spec](https://hl7.org/fhir/R4/chargeitem.html) |
| 19 | ChargeItemDefinition | `ChargeItemDefinitionBuilder` | [R4 spec](https://hl7.org/fhir/R4/chargeitemdefinition.html) |
| 20 | ChargeItemResponse | `ChargeItemResponseBuilder` | **not in R4** |
| 21 | Claim | `ClaimBuilder` | [R4 spec](https://hl7.org/fhir/R4/claim.html) |
| 22 | ClaimResponse | `ClaimResponseBuilder` | [R4 spec](https://hl7.org/fhir/R4/claimresponse.html) |
| 23 | ClinicalImpression | `ClinicalImpressionBuilder` | [R4 spec](https://hl7.org/fhir/R4/clinicalimpression.html) |
| 24 | Communication | `CommunicationBuilder` | [R4 spec](https://hl7.org/fhir/R4/communication.html) |
| 25 | CommunicationRequest | `CommunicationRequestBuilder` | [R4 spec](https://hl7.org/fhir/R4/communicationrequest.html) |
| 26 | Composition | `CompositionBuilder` | [R4 spec](https://hl7.org/fhir/R4/composition.html) |
| 27 | Condition | `ConditionBuilder` | [R4 spec](https://hl7.org/fhir/R4/condition.html) |
| 28 | Consent | `ConsentBuilder` | [R4 spec](https://hl7.org/fhir/R4/consent.html) |
| 29 | Contract | `ContractBuilder` | [R4 spec](https://hl7.org/fhir/R4/contract.html) |
| 30 | Coverage | `CoverageBuilder` | [R4 spec](https://hl7.org/fhir/R4/coverage.html) |
| 31 | CoverageEligibilityRequest | `CoverageEligibilityRequestBuilder` | [R4 spec](https://hl7.org/fhir/R4/coverageeligibilityrequest.html) |
| 32 | CoverageEligibilityResponse | `CoverageEligibilityResponseBuilder` | [R4 spec](https://hl7.org/fhir/R4/coverageeligibilityresponse.html) |
| 33 | DetectedIssue | `DetectedIssueBuilder` | [R4 spec](https://hl7.org/fhir/R4/detectedissue.html) |
| 34 | Device | `DeviceBuilder` | [R4 spec](https://hl7.org/fhir/R4/device.html) |
| 35 | DeviceDefinition | `DeviceDefinitionBuilder` | [R4 spec](https://hl7.org/fhir/R4/devicedefinition.html) |
| 36 | DeviceMetric | `DeviceMetricBuilder` | [R4 spec](https://hl7.org/fhir/R4/devicemetric.html) |
| 37 | DeviceRequest | `DeviceRequestBuilder` | [R4 spec](https://hl7.org/fhir/R4/devicerequest.html) |
| 38 | DeviceUseStatement | `DeviceUseStatementBuilder` | [R4 spec](https://hl7.org/fhir/R4/deviceusestatement.html) |
| 39 | DiagnosticReport | `DiagnosticReportBuilder` | [R4 spec](https://hl7.org/fhir/R4/diagnosticreport.html) |
| 40 | DocumentManifest | `DocumentManifestBuilder` | [R4 spec](https://hl7.org/fhir/R4/documentmanifest.html) |
| 41 | DocumentReference | `DocumentReferenceBuilder` | [R4 spec](https://hl7.org/fhir/R4/documentreference.html) |
| 42 | EffectEvidenceSynthesis | `EffectEvidenceSynthesisBuilder` | [R4 spec](https://hl7.org/fhir/R4/effectevidencesynthesis.html) |
| 43 | Encounter | `EncounterBuilder` | [R4 spec](https://hl7.org/fhir/R4/encounter.html) |
| 44 | Endpoint | `EndpointBuilder` | [R4 spec](https://hl7.org/fhir/R4/endpoint.html) |
| 45 | EnrollmentRequest | `EnrollmentRequestBuilder` | [R4 spec](https://hl7.org/fhir/R4/enrollmentrequest.html) |
| 46 | EnrollmentResponse | `EnrollmentResponseBuilder` | [R4 spec](https://hl7.org/fhir/R4/enrollmentresponse.html) |
| 47 | EpisodeOfCare | `EpisodeOfCareBuilder` | [R4 spec](https://hl7.org/fhir/R4/episodeofcare.html) |
| 48 | EventDefinition | `EventDefinitionBuilder` | [R4 spec](https://hl7.org/fhir/R4/eventdefinition.html) |
| 49 | Evidence | `EvidenceBuilder` | [R4 spec](https://hl7.org/fhir/R4/evidence.html) |
| 50 | EvidenceVariable | `EvidenceVariableBuilder` | [R4 spec](https://hl7.org/fhir/R4/evidencevariable.html) |
| 51 | ExampleScenario | `ExampleScenarioBuilder` | [R4 spec](https://hl7.org/fhir/R4/examplescenario.html) |
| 52 | ExplanationOfBenefit | `ExplanationOfBenefitBuilder` | [R4 spec](https://hl7.org/fhir/R4/explanationofbenefit.html) |
| 53 | FamilyMemberHistory | `FamilyMemberHistoryBuilder` | [R4 spec](https://hl7.org/fhir/R4/familymemberhistory.html) |
| 54 | Flag | `FlagBuilder` | [R4 spec](https://hl7.org/fhir/R4/flag.html) |
| 55 | GenomicStudy | `GenomicStudyBuilder` | **not in R4** |
| 56 | Goal | `GoalBuilder` | [R4 spec](https://hl7.org/fhir/R4/goal.html) |
| 57 | Group | `GroupBuilder` | [R4 spec](https://hl7.org/fhir/R4/group.html) |
| 58 | GuidanceResponse | `GuidanceResponseBuilder` | [R4 spec](https://hl7.org/fhir/R4/guidanceresponse.html) |
| 59 | HealthcareService | `HealthcareServiceBuilder` | [R4 spec](https://hl7.org/fhir/R4/healthcareservice.html) |
| 60 | ImagingManifest | `ImagingManifestBuilder` | **not in R4** |
| 61 | ImagingSelection | `ImagingSelectionBuilder` | **not in R4** |
| 62 | ImagingStudy | `ImagingStudyBuilder` | [R4 spec](https://hl7.org/fhir/R4/imagingstudy.html) |
| 63 | Immunization | `ImmunizationBuilder` | [R4 spec](https://hl7.org/fhir/R4/immunization.html) |
| 64 | ImmunizationEvaluation | `ImmunizationEvaluationBuilder` | [R4 spec](https://hl7.org/fhir/R4/immunizationevaluation.html) |
| 65 | ImmunizationRecommendation | `ImmunizationRecommendationBuilder` | [R4 spec](https://hl7.org/fhir/R4/immunizationrecommendation.html) |
| 66 | InsurancePlan | `InsurancePlanBuilder` | [R4 spec](https://hl7.org/fhir/R4/insuranceplan.html) |
| 67 | Invoice | `InvoiceBuilder` | [R4 spec](https://hl7.org/fhir/R4/invoice.html) |
| 68 | Library | `LibraryBuilder` | [R4 spec](https://hl7.org/fhir/R4/library.html) |
| 69 | Linkage | `LinkageBuilder` | [R4 spec](https://hl7.org/fhir/R4/linkage.html) |
| 70 | List | `ListResourceBuilder` | [R4 spec](https://hl7.org/fhir/R4/list.html) |
| 71 | Location | `LocationBuilder` | [R4 spec](https://hl7.org/fhir/R4/location.html) |
| 72 | Measure | `MeasureBuilder` | [R4 spec](https://hl7.org/fhir/R4/measure.html) |
| 73 | MeasureReport | `MeasureReportBuilder` | [R4 spec](https://hl7.org/fhir/R4/measurereport.html) |
| 74 | Media | `MediaBuilder` | [R4 spec](https://hl7.org/fhir/R4/media.html) |
| 75 | Medication | `MedicationBuilder` | [R4 spec](https://hl7.org/fhir/R4/medication.html) |
| 76 | MedicationAdministration | `MedicationAdministrationBuilder` | [R4 spec](https://hl7.org/fhir/R4/medicationadministration.html) |
| 77 | MedicationDispense | `MedicationDispenseBuilder` | [R4 spec](https://hl7.org/fhir/R4/medicationdispense.html) |
| 78 | MedicationKnowledge | `MedicationKnowledgeBuilder` | [R4 spec](https://hl7.org/fhir/R4/medicationknowledge.html) |
| 79 | MedicationRequest | `MedicationRequestBuilder` | [R4 spec](https://hl7.org/fhir/R4/medicationrequest.html) |
| 80 | MedicationStatement | `MedicationStatementBuilder` | [R4 spec](https://hl7.org/fhir/R4/medicationstatement.html) |
| 81 | MedicinalProduct | `MedicinalProductBuilder` | [R4 spec](https://hl7.org/fhir/R4/medicinalproduct.html) |
| 82 | MedicinalProductAuthorization | `MedicinalProductAuthorizationBuilder` | [R4 spec](https://hl7.org/fhir/R4/medicinalproductauthorization.html) |
| 83 | MedicinalProductContraindication | `MedicinalProductContraindicationBuilder` | [R4 spec](https://hl7.org/fhir/R4/medicinalproductcontraindication.html) |
| 84 | MedicinalProductIndication | `MedicinalProductIndicationBuilder` | [R4 spec](https://hl7.org/fhir/R4/medicinalproductindication.html) |
| 85 | MedicinalProductIngredient | `MedicinalProductIngredientBuilder` | [R4 spec](https://hl7.org/fhir/R4/medicinalproductingredient.html) |
| 86 | MedicinalProductInteraction | `MedicinalProductInteractionBuilder` | [R4 spec](https://hl7.org/fhir/R4/medicinalproductinteraction.html) |
| 87 | MedicinalProductManufactured | `MedicinalProductManufacturedBuilder` | [R4 spec](https://hl7.org/fhir/R4/medicinalproductmanufactured.html) |
| 88 | MedicinalProductPackaged | `MedicinalProductPackagedBuilder` | [R4 spec](https://hl7.org/fhir/R4/medicinalproductpackaged.html) |
| 89 | MedicinalProductPharmaceutical | `MedicinalProductPharmaceuticalBuilder` | [R4 spec](https://hl7.org/fhir/R4/medicinalproductpharmaceutical.html) |
| 90 | MedicinalProductUndesirableEffect | `MedicinalProductUndesirableEffectBuilder` | [R4 spec](https://hl7.org/fhir/R4/medicinalproductundesirableeffect.html) |
| 91 | MessageDefinition | `MessageDefinitionBuilder` | [R4 spec](https://hl7.org/fhir/R4/messagedefinition.html) |
| 92 | MessageHeader | `MessageHeaderBuilder` | [R4 spec](https://hl7.org/fhir/R4/messageheader.html) |
| 93 | MolecularSequence | `MolecularSequenceBuilder` | [R4 spec](https://hl7.org/fhir/R4/molecularsequence.html) |
| 94 | NutritionOrder | `NutritionOrderBuilder` | [R4 spec](https://hl7.org/fhir/R4/nutritionorder.html) |
| 95 | Observation | `ObservationBuilder` | [R4 spec](https://hl7.org/fhir/R4/observation.html) |
| 96 | ObservationDefinition | `ObservationDefinitionBuilder` | [R4 spec](https://hl7.org/fhir/R4/observationdefinition.html) |
| 97 | OperationOutcome | `OperationOutcomeBuilder` | [R4 spec](https://hl7.org/fhir/R4/operationoutcome.html) |
| 98 | Organization | `OrganizationBuilder` | [R4 spec](https://hl7.org/fhir/R4/organization.html) |
| 99 | OrganizationAffiliation | `OrganizationAffiliationBuilder` | [R4 spec](https://hl7.org/fhir/R4/organizationaffiliation.html) |
| 100 | Patient | `PatientBuilder` | [R4 spec](https://hl7.org/fhir/R4/patient.html) |
| 101 | PaymentNotice | `PaymentNoticeBuilder` | [R4 spec](https://hl7.org/fhir/R4/paymentnotice.html) |
| 102 | PaymentReconciliation | `PaymentReconciliationBuilder` | [R4 spec](https://hl7.org/fhir/R4/paymentreconciliation.html) |
| 103 | Person | `PersonBuilder` | [R4 spec](https://hl7.org/fhir/R4/person.html) |
| 104 | PlanDefinition | `PlanDefinitionBuilder` | [R4 spec](https://hl7.org/fhir/R4/plandefinition.html) |
| 105 | Practitioner | `PractitionerBuilder` | [R4 spec](https://hl7.org/fhir/R4/practitioner.html) |
| 106 | PractitionerRole | `PractitionerRoleBuilder` | [R4 spec](https://hl7.org/fhir/R4/practitionerrole.html) |
| 107 | Procedure | `ProcedureBuilder` | [R4 spec](https://hl7.org/fhir/R4/procedure.html) |
| 108 | Provenance | `ProvenanceBuilder` | [R4 spec](https://hl7.org/fhir/R4/provenance.html) |
| 109 | PurificationDecision | `PurificationDecisionBuilder` | **not in R4** |
| 110 | Questionnaire | `QuestionnaireBuilder` | [R4 spec](https://hl7.org/fhir/R4/questionnaire.html) |
| 111 | QuestionnaireResponse | `QuestionnaireResponseBuilder` | [R4 spec](https://hl7.org/fhir/R4/questionnaireresponse.html) |
| 112 | RelatedPerson | `RelatedPersonBuilder` | [R4 spec](https://hl7.org/fhir/R4/relatedperson.html) |
| 113 | RequestGroup | `RequestGroupBuilder` | [R4 spec](https://hl7.org/fhir/R4/requestgroup.html) |
| 114 | ResearchDefinition | `ResearchDefinitionBuilder` | [R4 spec](https://hl7.org/fhir/R4/researchdefinition.html) |
| 115 | ResearchElementDefinition | `ResearchElementDefinitionBuilder` | [R4 spec](https://hl7.org/fhir/R4/researchelementdefinition.html) |
| 116 | ResearchStudy | `ResearchStudyBuilder` | [R4 spec](https://hl7.org/fhir/R4/researchstudy.html) |
| 117 | ResearchSubject | `ResearchSubjectBuilder` | [R4 spec](https://hl7.org/fhir/R4/researchsubject.html) |
| 118 | ResourceGuide | `ResourceGuideBuilder` | **not in R4** |
| 119 | RiskAssessment | `RiskAssessmentBuilder` | [R4 spec](https://hl7.org/fhir/R4/riskassessment.html) |
| 120 | RiskEvidenceSynthesis | `RiskEvidenceSynthesisBuilder` | [R4 spec](https://hl7.org/fhir/R4/riskevidencesynthesis.html) |
| 121 | Schedule | `ScheduleBuilder` | [R4 spec](https://hl7.org/fhir/R4/schedule.html) |
| 122 | SearchParameter | `SearchParameterBuilder` | [R4 spec](https://hl7.org/fhir/R4/searchparameter.html) |
| 123 | ServiceRequest | `ServiceRequestBuilder` | [R4 spec](https://hl7.org/fhir/R4/servicerequest.html) |
| 124 | Slot | `SlotBuilder` | [R4 spec](https://hl7.org/fhir/R4/slot.html) |
| 125 | Specimen | `SpecimenBuilder` | [R4 spec](https://hl7.org/fhir/R4/specimen.html) |
| 126 | SpecimenDefinition | `SpecimenDefinitionBuilder` | [R4 spec](https://hl7.org/fhir/R4/specimendefinition.html) |
| 127 | Subscription | `SubscriptionBuilder` | [R4 spec](https://hl7.org/fhir/R4/subscription.html) |
| 128 | Substance | `SubstanceBuilder` | [R4 spec](https://hl7.org/fhir/R4/substance.html) |
| 129 | SubstanceNucleicAcid | `SubstanceNucleicAcidBuilder` | [R4 spec](https://hl7.org/fhir/R4/substancenucleicacid.html) |
| 130 | SubstancePolymer | `SubstancePolymerBuilder` | [R4 spec](https://hl7.org/fhir/R4/substancepolymer.html) |
| 131 | SubstanceProtein | `SubstanceProteinBuilder` | [R4 spec](https://hl7.org/fhir/R4/substanceprotein.html) |
| 132 | SubstanceReferenceInformation | `SubstanceReferenceInformationBuilder` | [R4 spec](https://hl7.org/fhir/R4/substancereferenceinformation.html) |
| 133 | SubstanceSourceMaterial | `SubstanceSourceMaterialBuilder` | [R4 spec](https://hl7.org/fhir/R4/substancesourcematerial.html) |
| 134 | SubstanceSpecification | `SubstanceSpecificationBuilder` | [R4 spec](https://hl7.org/fhir/R4/substancespecification.html) |
| 135 | SupplyDelivery | `SupplyDeliveryBuilder` | [R4 spec](https://hl7.org/fhir/R4/supplydelivery.html) |
| 136 | SupplyRequest | `SupplyRequestBuilder` | [R4 spec](https://hl7.org/fhir/R4/supplyrequest.html) |
| 137 | Task | `TaskBuilder` | [R4 spec](https://hl7.org/fhir/R4/task.html) |
| 138 | TestReport | `TestReportBuilder` | [R4 spec](https://hl7.org/fhir/R4/testreport.html) |
| 139 | TestScript | `TestScriptBuilder` | [R4 spec](https://hl7.org/fhir/R4/testscript.html) |
| 140 | VerificationResult | `VerificationResultBuilder` | [R4 spec](https://hl7.org/fhir/R4/verificationresult.html) |
| 141 | VisionPrescription | `VisionPrescriptionBuilder` | [R4 spec](https://hl7.org/fhir/R4/visionprescription.html) |
