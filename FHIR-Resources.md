# FHIR resources

**Bahasa / Language:** [English](#english) · [Bahasa Indonesia](#bahasa-indonesia)

---

## English

141 resources are implemented in this package: every one has a `PayloadBuilder` and a matching parser,
so a payload can be built and a response can be read back with the same element names.

| what | how to check |
|---|---|
| builder count | `ls src/builder/*.ts | grep -v .test.ts | grep -v index | grep -v datatypeInput | wc -l` → 141 |
| parser count | `ls src/parser/*Parser.ts | wc -l` → 142 (141 resources + `Bundle`) |
| R4 membership | `data/r4_elements.json`, generated from the official HL7 `profiles-resources.json` |

Seven builders target resources that do **not** exist in FHIR R4 (`BillingStatus`, `ChargeItemResponse`,
`GenomicStudy`, `ImagingManifest`, `ImagingSelection`, `PurificationDecision`, `ResourceGuide`). They are
kept for existing callers; a FHIR R4 server rejects those payloads. They are marked `not in R4` below.

Which of these SATUSEHAT actually accepts is decided by the SATUSEHAT implementation guide, not by this
table. Use the guide to choose the resources for a use case, then this table to see whether the package
can build them.

---

## Bahasa Indonesia

141 resource tersedia di paket ini: semuanya punya `PayloadBuilder` dan parser pasangannya, jadi payload
bisa dibangun dan respons bisa dibaca kembali dengan nama elemen yang sama.

| hal | cara memeriksa |
|---|---|
| jumlah builder | `ls src/builder/*.ts | grep -v .test.ts | grep -v index | grep -v datatypeInput | wc -l` → 141 |
| jumlah parser | `ls src/parser/*Parser.ts | wc -l` → 142 (141 resource + `Bundle`) |
| keanggotaan R4 | `data/r4_elements.json`, dihasilkan dari `profiles-resources.json` HL7 resmi |

Tujuh builder menyasar resource yang **tidak** ada di FHIR R4 (`BillingStatus`, `ChargeItemResponse`,
`GenomicStudy`, `ImagingManifest`, `ImagingSelection`, `PurificationDecision`, `ResourceGuide`).
Dipertahankan untuk pemanggil lama; server FHIR R4 akan menolak payload tersebut. Ketujuhnya bertanda
`not in R4` di bawah.

Resource mana yang benar-benar diterima SATUSEHAT ditentukan implementation guide SATUSEHAT, bukan tabel
ini. Pakai IG untuk memilih resource bagi satu kasus, lalu tabel ini untuk melihat apakah paket bisa
membangunnya.

---

## Resource index

| # | Resource | Builder | Parser | Spec |
|---|---|---|---|---|
| 1 | Account | `AccountBuilder` | yes | [R4](https://hl7.org/fhir/R4/account.html) |
| 2 | ActivityDefinition | `ActivityDefinitionBuilder` | yes | [R4](https://hl7.org/fhir/R4/activitydefinition.html) |
| 3 | AdverseEvent | `AdverseEventBuilder` | yes | [R4](https://hl7.org/fhir/R4/adverseevent.html) |
| 4 | AllergyIntolerance | `AllergyIntoleranceBuilder` | yes | [R4](https://hl7.org/fhir/R4/allergyintolerance.html) |
| 5 | Appointment | `AppointmentBuilder` | yes | [R4](https://hl7.org/fhir/R4/appointment.html) |
| 6 | AppointmentResponse | `AppointmentResponseBuilder` | yes | [R4](https://hl7.org/fhir/R4/appointmentresponse.html) |
| 7 | AuditEvent | `AuditEventBuilder` | yes | [R4](https://hl7.org/fhir/R4/auditevent.html) |
| 8 | Basic | `BasicBuilder` | yes | [R4](https://hl7.org/fhir/R4/basic.html) |
| 9 | BillingStatus | `BillingStatusBuilder` | yes | **not in R4** |
| 10 | Binary | `BinaryBuilder` | yes | [R4](https://hl7.org/fhir/R4/binary.html) |
| 11 | BiologicallyDerivedProduct | `BiologicallyDerivedProductBuilder` | yes | [R4](https://hl7.org/fhir/R4/biologicallyderivedproduct.html) |
| 12 | BodyStructure | `BodyStructureBuilder` | yes | [R4](https://hl7.org/fhir/R4/bodystructure.html) |
| 13 | Bundle | `BundleBuilder` | yes | [R4](https://hl7.org/fhir/R4/bundle.html) |
| 14 | CapabilityStatement | `CapabilityStatementBuilder` | yes | [R4](https://hl7.org/fhir/R4/capabilitystatement.html) |
| 15 | CarePlan | `CarePlanBuilder` | yes | [R4](https://hl7.org/fhir/R4/careplan.html) |
| 16 | CareTeam | `CareTeamBuilder` | yes | [R4](https://hl7.org/fhir/R4/careteam.html) |
| 17 | CatalogEntry | `CatalogEntryBuilder` | yes | [R4](https://hl7.org/fhir/R4/catalogentry.html) |
| 18 | ChargeItem | `ChargeItemBuilder` | yes | [R4](https://hl7.org/fhir/R4/chargeitem.html) |
| 19 | ChargeItemDefinition | `ChargeItemDefinitionBuilder` | yes | [R4](https://hl7.org/fhir/R4/chargeitemdefinition.html) |
| 20 | ChargeItemResponse | `ChargeItemResponseBuilder` | yes | **not in R4** |
| 21 | Claim | `ClaimBuilder` | yes | [R4](https://hl7.org/fhir/R4/claim.html) |
| 22 | ClaimResponse | `ClaimResponseBuilder` | yes | [R4](https://hl7.org/fhir/R4/claimresponse.html) |
| 23 | ClinicalImpression | `ClinicalImpressionBuilder` | yes | [R4](https://hl7.org/fhir/R4/clinicalimpression.html) |
| 24 | Communication | `CommunicationBuilder` | yes | [R4](https://hl7.org/fhir/R4/communication.html) |
| 25 | CommunicationRequest | `CommunicationRequestBuilder` | yes | [R4](https://hl7.org/fhir/R4/communicationrequest.html) |
| 26 | Composition | `CompositionBuilder` | yes | [R4](https://hl7.org/fhir/R4/composition.html) |
| 27 | Condition | `ConditionBuilder` | yes | [R4](https://hl7.org/fhir/R4/condition.html) |
| 28 | Consent | `ConsentBuilder` | yes | [R4](https://hl7.org/fhir/R4/consent.html) |
| 29 | Contract | `ContractBuilder` | yes | [R4](https://hl7.org/fhir/R4/contract.html) |
| 30 | Coverage | `CoverageBuilder` | yes | [R4](https://hl7.org/fhir/R4/coverage.html) |
| 31 | CoverageEligibilityRequest | `CoverageEligibilityRequestBuilder` | yes | [R4](https://hl7.org/fhir/R4/coverageeligibilityrequest.html) |
| 32 | CoverageEligibilityResponse | `CoverageEligibilityResponseBuilder` | yes | [R4](https://hl7.org/fhir/R4/coverageeligibilityresponse.html) |
| 33 | DetectedIssue | `DetectedIssueBuilder` | yes | [R4](https://hl7.org/fhir/R4/detectedissue.html) |
| 34 | Device | `DeviceBuilder` | yes | [R4](https://hl7.org/fhir/R4/device.html) |
| 35 | DeviceDefinition | `DeviceDefinitionBuilder` | yes | [R4](https://hl7.org/fhir/R4/devicedefinition.html) |
| 36 | DeviceMetric | `DeviceMetricBuilder` | yes | [R4](https://hl7.org/fhir/R4/devicemetric.html) |
| 37 | DeviceRequest | `DeviceRequestBuilder` | yes | [R4](https://hl7.org/fhir/R4/devicerequest.html) |
| 38 | DeviceUseStatement | `DeviceUseStatementBuilder` | yes | [R4](https://hl7.org/fhir/R4/deviceusestatement.html) |
| 39 | DiagnosticReport | `DiagnosticReportBuilder` | yes | [R4](https://hl7.org/fhir/R4/diagnosticreport.html) |
| 40 | DocumentManifest | `DocumentManifestBuilder` | yes | [R4](https://hl7.org/fhir/R4/documentmanifest.html) |
| 41 | DocumentReference | `DocumentReferenceBuilder` | yes | [R4](https://hl7.org/fhir/R4/documentreference.html) |
| 42 | EffectEvidenceSynthesis | `EffectEvidenceSynthesisBuilder` | yes | [R4](https://hl7.org/fhir/R4/effectevidencesynthesis.html) |
| 43 | Encounter | `EncounterBuilder` | yes | [R4](https://hl7.org/fhir/R4/encounter.html) |
| 44 | Endpoint | `EndpointBuilder` | yes | [R4](https://hl7.org/fhir/R4/endpoint.html) |
| 45 | EnrollmentRequest | `EnrollmentRequestBuilder` | yes | [R4](https://hl7.org/fhir/R4/enrollmentrequest.html) |
| 46 | EnrollmentResponse | `EnrollmentResponseBuilder` | yes | [R4](https://hl7.org/fhir/R4/enrollmentresponse.html) |
| 47 | EpisodeOfCare | `EpisodeOfCareBuilder` | yes | [R4](https://hl7.org/fhir/R4/episodeofcare.html) |
| 48 | EventDefinition | `EventDefinitionBuilder` | yes | [R4](https://hl7.org/fhir/R4/eventdefinition.html) |
| 49 | Evidence | `EvidenceBuilder` | yes | [R4](https://hl7.org/fhir/R4/evidence.html) |
| 50 | EvidenceVariable | `EvidenceVariableBuilder` | yes | [R4](https://hl7.org/fhir/R4/evidencevariable.html) |
| 51 | ExampleScenario | `ExampleScenarioBuilder` | yes | [R4](https://hl7.org/fhir/R4/examplescenario.html) |
| 52 | ExplanationOfBenefit | `ExplanationOfBenefitBuilder` | yes | [R4](https://hl7.org/fhir/R4/explanationofbenefit.html) |
| 53 | FamilyMemberHistory | `FamilyMemberHistoryBuilder` | yes | [R4](https://hl7.org/fhir/R4/familymemberhistory.html) |
| 54 | Flag | `FlagBuilder` | yes | [R4](https://hl7.org/fhir/R4/flag.html) |
| 55 | GenomicStudy | `GenomicStudyBuilder` | yes | **not in R4** |
| 56 | Goal | `GoalBuilder` | yes | [R4](https://hl7.org/fhir/R4/goal.html) |
| 57 | Group | `GroupBuilder` | yes | [R4](https://hl7.org/fhir/R4/group.html) |
| 58 | GuidanceResponse | `GuidanceResponseBuilder` | yes | [R4](https://hl7.org/fhir/R4/guidanceresponse.html) |
| 59 | HealthcareService | `HealthcareServiceBuilder` | yes | [R4](https://hl7.org/fhir/R4/healthcareservice.html) |
| 60 | ImagingManifest | `ImagingManifestBuilder` | yes | **not in R4** |
| 61 | ImagingSelection | `ImagingSelectionBuilder` | yes | **not in R4** |
| 62 | ImagingStudy | `ImagingStudyBuilder` | yes | [R4](https://hl7.org/fhir/R4/imagingstudy.html) |
| 63 | Immunization | `ImmunizationBuilder` | yes | [R4](https://hl7.org/fhir/R4/immunization.html) |
| 64 | ImmunizationEvaluation | `ImmunizationEvaluationBuilder` | yes | [R4](https://hl7.org/fhir/R4/immunizationevaluation.html) |
| 65 | ImmunizationRecommendation | `ImmunizationRecommendationBuilder` | yes | [R4](https://hl7.org/fhir/R4/immunizationrecommendation.html) |
| 66 | InsurancePlan | `InsurancePlanBuilder` | yes | [R4](https://hl7.org/fhir/R4/insuranceplan.html) |
| 67 | Invoice | `InvoiceBuilder` | yes | [R4](https://hl7.org/fhir/R4/invoice.html) |
| 68 | Library | `LibraryBuilder` | yes | [R4](https://hl7.org/fhir/R4/library.html) |
| 69 | Linkage | `LinkageBuilder` | yes | [R4](https://hl7.org/fhir/R4/linkage.html) |
| 70 | List | `ListResourceBuilder` | yes | [R4](https://hl7.org/fhir/R4/list.html) |
| 71 | Location | `LocationBuilder` | yes | [R4](https://hl7.org/fhir/R4/location.html) |
| 72 | Measure | `MeasureBuilder` | yes | [R4](https://hl7.org/fhir/R4/measure.html) |
| 73 | MeasureReport | `MeasureReportBuilder` | yes | [R4](https://hl7.org/fhir/R4/measurereport.html) |
| 74 | Media | `MediaBuilder` | yes | [R4](https://hl7.org/fhir/R4/media.html) |
| 75 | Medication | `MedicationBuilder` | yes | [R4](https://hl7.org/fhir/R4/medication.html) |
| 76 | MedicationAdministration | `MedicationAdministrationBuilder` | yes | [R4](https://hl7.org/fhir/R4/medicationadministration.html) |
| 77 | MedicationDispense | `MedicationDispenseBuilder` | yes | [R4](https://hl7.org/fhir/R4/medicationdispense.html) |
| 78 | MedicationKnowledge | `MedicationKnowledgeBuilder` | yes | [R4](https://hl7.org/fhir/R4/medicationknowledge.html) |
| 79 | MedicationRequest | `MedicationRequestBuilder` | yes | [R4](https://hl7.org/fhir/R4/medicationrequest.html) |
| 80 | MedicationStatement | `MedicationStatementBuilder` | yes | [R4](https://hl7.org/fhir/R4/medicationstatement.html) |
| 81 | MedicinalProduct | `MedicinalProductBuilder` | yes | [R4](https://hl7.org/fhir/R4/medicinalproduct.html) |
| 82 | MedicinalProductAuthorization | `MedicinalProductAuthorizationBuilder` | yes | [R4](https://hl7.org/fhir/R4/medicinalproductauthorization.html) |
| 83 | MedicinalProductContraindication | `MedicinalProductContraindicationBuilder` | yes | [R4](https://hl7.org/fhir/R4/medicinalproductcontraindication.html) |
| 84 | MedicinalProductIndication | `MedicinalProductIndicationBuilder` | yes | [R4](https://hl7.org/fhir/R4/medicinalproductindication.html) |
| 85 | MedicinalProductIngredient | `MedicinalProductIngredientBuilder` | yes | [R4](https://hl7.org/fhir/R4/medicinalproductingredient.html) |
| 86 | MedicinalProductInteraction | `MedicinalProductInteractionBuilder` | yes | [R4](https://hl7.org/fhir/R4/medicinalproductinteraction.html) |
| 87 | MedicinalProductManufactured | `MedicinalProductManufacturedBuilder` | yes | [R4](https://hl7.org/fhir/R4/medicinalproductmanufactured.html) |
| 88 | MedicinalProductPackaged | `MedicinalProductPackagedBuilder` | yes | [R4](https://hl7.org/fhir/R4/medicinalproductpackaged.html) |
| 89 | MedicinalProductPharmaceutical | `MedicinalProductPharmaceuticalBuilder` | yes | [R4](https://hl7.org/fhir/R4/medicinalproductpharmaceutical.html) |
| 90 | MedicinalProductUndesirableEffect | `MedicinalProductUndesirableEffectBuilder` | yes | [R4](https://hl7.org/fhir/R4/medicinalproductundesirableeffect.html) |
| 91 | MessageDefinition | `MessageDefinitionBuilder` | yes | [R4](https://hl7.org/fhir/R4/messagedefinition.html) |
| 92 | MessageHeader | `MessageHeaderBuilder` | yes | [R4](https://hl7.org/fhir/R4/messageheader.html) |
| 93 | MolecularSequence | `MolecularSequenceBuilder` | yes | [R4](https://hl7.org/fhir/R4/molecularsequence.html) |
| 94 | NutritionOrder | `NutritionOrderBuilder` | yes | [R4](https://hl7.org/fhir/R4/nutritionorder.html) |
| 95 | Observation | `ObservationBuilder` | yes | [R4](https://hl7.org/fhir/R4/observation.html) |
| 96 | ObservationDefinition | `ObservationDefinitionBuilder` | yes | [R4](https://hl7.org/fhir/R4/observationdefinition.html) |
| 97 | OperationOutcome | `OperationOutcomeBuilder` | yes | [R4](https://hl7.org/fhir/R4/operationoutcome.html) |
| 98 | Organization | `OrganizationBuilder` | yes | [R4](https://hl7.org/fhir/R4/organization.html) |
| 99 | OrganizationAffiliation | `OrganizationAffiliationBuilder` | yes | [R4](https://hl7.org/fhir/R4/organizationaffiliation.html) |
| 100 | Patient | `PatientBuilder` | yes | [R4](https://hl7.org/fhir/R4/patient.html) |
| 101 | PaymentNotice | `PaymentNoticeBuilder` | yes | [R4](https://hl7.org/fhir/R4/paymentnotice.html) |
| 102 | PaymentReconciliation | `PaymentReconciliationBuilder` | yes | [R4](https://hl7.org/fhir/R4/paymentreconciliation.html) |
| 103 | Person | `PersonBuilder` | yes | [R4](https://hl7.org/fhir/R4/person.html) |
| 104 | PlanDefinition | `PlanDefinitionBuilder` | yes | [R4](https://hl7.org/fhir/R4/plandefinition.html) |
| 105 | Practitioner | `PractitionerBuilder` | yes | [R4](https://hl7.org/fhir/R4/practitioner.html) |
| 106 | PractitionerRole | `PractitionerRoleBuilder` | yes | [R4](https://hl7.org/fhir/R4/practitionerrole.html) |
| 107 | Procedure | `ProcedureBuilder` | yes | [R4](https://hl7.org/fhir/R4/procedure.html) |
| 108 | Provenance | `ProvenanceBuilder` | yes | [R4](https://hl7.org/fhir/R4/provenance.html) |
| 109 | PurificationDecision | `PurificationDecisionBuilder` | yes | **not in R4** |
| 110 | Questionnaire | `QuestionnaireBuilder` | yes | [R4](https://hl7.org/fhir/R4/questionnaire.html) |
| 111 | QuestionnaireResponse | `QuestionnaireResponseBuilder` | yes | [R4](https://hl7.org/fhir/R4/questionnaireresponse.html) |
| 112 | RelatedPerson | `RelatedPersonBuilder` | yes | [R4](https://hl7.org/fhir/R4/relatedperson.html) |
| 113 | RequestGroup | `RequestGroupBuilder` | yes | [R4](https://hl7.org/fhir/R4/requestgroup.html) |
| 114 | ResearchDefinition | `ResearchDefinitionBuilder` | yes | [R4](https://hl7.org/fhir/R4/researchdefinition.html) |
| 115 | ResearchElementDefinition | `ResearchElementDefinitionBuilder` | yes | [R4](https://hl7.org/fhir/R4/researchelementdefinition.html) |
| 116 | ResearchStudy | `ResearchStudyBuilder` | yes | [R4](https://hl7.org/fhir/R4/researchstudy.html) |
| 117 | ResearchSubject | `ResearchSubjectBuilder` | yes | [R4](https://hl7.org/fhir/R4/researchsubject.html) |
| 118 | ResourceGuide | `ResourceGuideBuilder` | yes | **not in R4** |
| 119 | RiskAssessment | `RiskAssessmentBuilder` | yes | [R4](https://hl7.org/fhir/R4/riskassessment.html) |
| 120 | RiskEvidenceSynthesis | `RiskEvidenceSynthesisBuilder` | yes | [R4](https://hl7.org/fhir/R4/riskevidencesynthesis.html) |
| 121 | Schedule | `ScheduleBuilder` | yes | [R4](https://hl7.org/fhir/R4/schedule.html) |
| 122 | SearchParameter | `SearchParameterBuilder` | yes | [R4](https://hl7.org/fhir/R4/searchparameter.html) |
| 123 | ServiceRequest | `ServiceRequestBuilder` | yes | [R4](https://hl7.org/fhir/R4/servicerequest.html) |
| 124 | Slot | `SlotBuilder` | yes | [R4](https://hl7.org/fhir/R4/slot.html) |
| 125 | Specimen | `SpecimenBuilder` | yes | [R4](https://hl7.org/fhir/R4/specimen.html) |
| 126 | SpecimenDefinition | `SpecimenDefinitionBuilder` | yes | [R4](https://hl7.org/fhir/R4/specimendefinition.html) |
| 127 | Subscription | `SubscriptionBuilder` | yes | [R4](https://hl7.org/fhir/R4/subscription.html) |
| 128 | Substance | `SubstanceBuilder` | yes | [R4](https://hl7.org/fhir/R4/substance.html) |
| 129 | SubstanceNucleicAcid | `SubstanceNucleicAcidBuilder` | yes | [R4](https://hl7.org/fhir/R4/substancenucleicacid.html) |
| 130 | SubstancePolymer | `SubstancePolymerBuilder` | yes | [R4](https://hl7.org/fhir/R4/substancepolymer.html) |
| 131 | SubstanceProtein | `SubstanceProteinBuilder` | yes | [R4](https://hl7.org/fhir/R4/substanceprotein.html) |
| 132 | SubstanceReferenceInformation | `SubstanceReferenceInformationBuilder` | yes | [R4](https://hl7.org/fhir/R4/substancereferenceinformation.html) |
| 133 | SubstanceSourceMaterial | `SubstanceSourceMaterialBuilder` | yes | [R4](https://hl7.org/fhir/R4/substancesourcematerial.html) |
| 134 | SubstanceSpecification | `SubstanceSpecificationBuilder` | yes | [R4](https://hl7.org/fhir/R4/substancespecification.html) |
| 135 | SupplyDelivery | `SupplyDeliveryBuilder` | yes | [R4](https://hl7.org/fhir/R4/supplydelivery.html) |
| 136 | SupplyRequest | `SupplyRequestBuilder` | yes | [R4](https://hl7.org/fhir/R4/supplyrequest.html) |
| 137 | Task | `TaskBuilder` | yes | [R4](https://hl7.org/fhir/R4/task.html) |
| 138 | TestReport | `TestReportBuilder` | yes | [R4](https://hl7.org/fhir/R4/testreport.html) |
| 139 | TestScript | `TestScriptBuilder` | yes | [R4](https://hl7.org/fhir/R4/testscript.html) |
| 140 | VerificationResult | `VerificationResultBuilder` | yes | [R4](https://hl7.org/fhir/R4/verificationresult.html) |
| 141 | VisionPrescription | `VisionPrescriptionBuilder` | yes | [R4](https://hl7.org/fhir/R4/visionprescription.html) |
