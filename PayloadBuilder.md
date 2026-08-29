# PayloadBuilder

Fluent builder classes for constructing FHIR resource payloads. All builders implement a `Build()` method that returns nil-filtered FHIR JSON.

---

## All 112 PayloadBuilder Classes

| # | Resource | Builder | Key Methods | FHIR Spec |
|---|----------|---------|-------------|-----------|
| 1 | Account | AccountBuilder | setStatus(), setType(), setName(), addSubject() | [HL7 FHIR](https://hl7.org/fhir/R4/account.html) |
| 2 | AdverseEvent | AdverseEventBuilder | setStatus(), setEventParticipant(), setSubject() | [HL7 FHIR](https://hl7.org/fhir/R4/adverseevent.html) |
| 3 | AllergyIntolerance | AllergyIntoleranceBuilder | setClinicalStatus(), setCode(), setPatient() | [HL7 FHIR](https://hl7.org/fhir/R4/allergyintolerance.html) |
| 4 | Appointment | AppointmentBuilder | setStatus(), setServiceType(), addParticipant() | [HL7 FHIR](https://hl7.org/fhir/R4/appointment.html) |
| 5 | AppointmentResponse | AppointmentResponseBuilder | setAppointment(), setParticipantStatus(), setActor() | [HL7 FHIR](https://hl7.org/fhir/R4/appointmentresponse.html) |
| 6 | AuditEvent | AuditEventBuilder | setAction(), setRecorded(), addAgent() | [HL7 FHIR](https://hl7.org/fhir/R4/auditevent.html) |
| 7 | Basic | BasicBuilder | setCode(), setSubject() | [HL7 FHIR](https://hl7.org/fhir/R4/basic.html) |
| 8 | Binary | BinaryBuilder | setContentType(), setSecurityContext() | [HL7 FHIR](https://hl7.org/fhir/R4/binary.html) |
| 9 | BiologicallyDerivedProduct | BiologicallyDerivedProductBuilder | setProductCode(), setStatus(), setRequest() | [HL7 FHIR](https://hl7.org/fhir/R4/biologicallyderivedproduct.html) |
| 10 | BodyStructure | BodyStructureBuilder | setLocation(), setMorphology(), setPatient() | [HL7 FHIR](https://hl7.org/fhir/R4/bodystructure.html) |
| 11 | Bundle | BundleBuilder | setType(), addEntry(), addPatientEntry() | [HL7 FHIR](https://hl7.org/fhir/R4/bundle.html) |
| 12 | CarePlan | CarePlanBuilder | setStatus(), setIntent(), setSubject(), addActivity() | [HL7 FHIR](https://hl7.org/fhir/R4/careplan.html) |
| 13 | CareTeam | CareTeamBuilder | setStatus(), setSubject(), addParticipant() | [HL7 FHIR](https://hl7.org/fhir/R4/careteam.html) |
| 14 | ChargeItem | ChargeItemBuilder | setStatus(), setCode(), setSubject(), setOccurrence() | [HL7 FHIR](https://hl7.org/fhir/R4/chargeitem.html) |
| 15 | ChargeItemDefinition | ChargeItemDefinitionBuilder | setUrl(), setVersion(), setName(), setStatus(), setCode() | [HL7 FHIR](https://hl7.org/fhir/R4/chargeitemdefinition.html) |
| 16 | ChargeItemResponse | ChargeItemResponseBuilder | setStatus(), setChargeItem(), setRequest(), setOutcome() | [HL7 FHIR](https://hl7.org/fhir/R4/chargeitemresponse.html) |
| 17 | Claim | ClaimBuilder | setStatus(), setType(), setUse(), setPatient() | [HL7 FHIR](https://hl7.org/fhir/R4/claim.html) |
| 18 | ClaimResponse | ClaimResponseBuilder | setStatus(), setRequest(), setOutcome(), addItem() | [HL7 FHIR](https://hl7.org/fhir/R4/claimresponse.html) |
| 19 | ClinicalImpression | ClinicalImpressionBuilder | setStatus(), setCode(), setSubject(), setAssessor() | [HL7 FHIR](https://hl7.org/fhir/R4/clinicalimpression.html) |
| 20 | Communication | CommunicationBuilder | setStatus(), setSent(), addRecipient() | [HL7 FHIR](https://hl7.org/fhir/R4/communication.html) |
| 21 | CommunicationRequest | CommunicationRequestBuilder | setStatus(), setIntent(), addRecipient() | [HL7 FHIR](https://hl7.org/fhir/R4/communicationrequest.html) |
| 22 | Composition | CompositionBuilder | setStatus(), setType(), setSubject(), addSection() | [HL7 FHIR](https://hl7.org/fhir/R4/composition.html) |
| 23 | Condition | ConditionBuilder | setClinicalStatus(), setCode(), setSubject(), setEncounter() | [HL7 FHIR](https://hl7.org/fhir/R4/condition.html) |
| 24 | Consent | ConsentBuilder | setStatus(), setScope(), setPatient() | [HL7 FHIR](https://hl7.org/fhir/R4/consent.html) |
| 25 | Contract | ContractBuilder | setStatus(), setSubject(), setAuthority() | [HL7 FHIR](https://hl7.org/fhir/R4/contract.html) |
| 26 | Coverage | CoverageBuilder | setStatus(), setPolicyHolder(), setSubscriber() | [HL7 FHIR](https://hl7.org/fhir/R4/coverage.html) |
| 27 | CoverageEligibilityRequest | CoverageEligibilityRequestBuilder | setStatus(), setPurpose(), setPatient(), setServicedDate() | [HL7 FHIR](https://hl7.org/fhir/R4/coverageeligibilityrequest.html) |
| 28 | CoverageEligibilityResponse | CoverageEligibilityResponseBuilder | setStatus(), setPurpose(), setPatient(), setRequest() | [HL7 FHIR](https://hl7.org/fhir/R4/coverageeligibilityresponse.html) |
| 29 | DetectedIssue | DetectedIssueBuilder | setStatus(), setCode(), setPatient(), setImplication() | [HL7 FHIR](https://hl7.org/fhir/R4/detectedissue.html) |
| 30 | Device | DeviceBuilder | setDeviceName(), setType(), setStatus(), setManufacturer() | [HL7 FHIR](https://hl7.org/fhir/R4/device.html) |
| 31 | DeviceDefinition | DeviceDefinitionBuilder | setDeviceName(), setManufacturer(), setType() | [HL7 FHIR](https://hl7.org/fhir/R4/devicedefinition.html) |
| 32 | DeviceRequest | DeviceRequestBuilder | setStatus(), setIntent(), setCode(), setSubject() | [HL7 FHIR](https://hl7.org/fhir/R4/devicerequest.html) |
| 33 | DeviceUseStatement | DeviceUseStatementBuilder | setStatus(), setDevice(), setSubject() | [HL7 FHIR](https://hl7.org/fhir/R4/deviceusestatement.html) |
| 34 | DiagnosticReport | DiagnosticReportBuilder | setStatus(), setCode(), setSubject(), addResult() | [HL7 FHIR](https://hl7.org/fhir/R4/diagnosticreport.html) |
| 35 | DocumentReference | DocumentReferenceBuilder | setStatus(), setType(), setSubject(), setDescription() | [HL7 FHIR](https://hl7.org/fhir/R4/documentreference.html) |
| 36 | EffectEvidenceSynthesis | EffectEvidenceSynthesisBuilder | setName(), setStatus(), setExposure() | [HL7 FHIR](https://hl7.org/fhir/R4/effectevidencesynthesis.html) |
| 37 | Encounter | EncounterBuilder | setStatus(), setClass(), setPatient(), addDiagnosis() | [HL7 FHIR](https://hl7.org/fhir/R4/encounter.html) |
| 38 | EnrollmentRequest | EnrollmentRequestBuilder | setStatus(), setBeneficiary(), setCoverage() | [HL7 FHIR](https://hl7.org/fhir/R4/enrollmentrequest.html) |
| 39 | EpisodeOfCare | EpisodeOfCareBuilder | setStatus(), setType(), setPatient(), setManagingOrganization() | [HL7 FHIR](https://hl7.org/fhir/R4/episodeofcare.html) |
| 40 | EventDefinition | EventDefinitionBuilder | setUrl(), setName(), setStatus(), setPurpose() | [HL7 FHIR](https://hl7.org/fhir/R4/eventdefinition.html) |
| 41 | Evidence | EvidenceBuilder | setStatus(), setTitle(), setExposureBackground() | [HL7 FHIR](https://hl7.org/fhir/R4/evidence.html) |
| 42 | EvidenceVariable | EvidenceVariableBuilder | setName(), setStatus(), setType(), setActualType() | [HL7 FHIR](https://hl7.org/fhir/R4/evidencevariable.html) |
| 43 | ExampleScenario | ExampleScenarioBuilder | setName(), setStatus(), addActor(), addInstance() | [HL7 FHIR](https://hl7.org/fhir/R4/examplescenario.html) |
| 44 | FamilyMemberHistory | FamilyMemberHistoryBuilder | setStatus(), setPatient(), setRelationship(), setCode() | [HL7 FHIR](https://hl7.org/fhir/R4/familymemberhistory.html) |
| 45 | Flag | FlagBuilder | setStatus(), setCode(), setSubject(), setPeriod() | [HL7 FHIR](https://hl7.org/fhir/R4/flag.html) |
| 46 | GenomicStudy | GenomicStudyBuilder | setStatus(), setType(), setSubject(), addBasedOn() | [HL7 FHIR](https://hl7.org/fhir/R4/genomicstudy.html) |
| 47 | Goal | GoalBuilder | setLifecycleStatus(), setDescription(), setSubject(), addOutcome() | [HL7 FHIR](https://hl7.org/fhir/R4/goal.html) |
| 48 | Group | GroupBuilder | setType(), setActive(), setName(), addMemberEntity() | [HL7 FHIR](https://hl7.org/fhir/R4/group.html) |
| 49 | GuidanceResponse | GuidanceResponseBuilder | setIdentifier(), setModule(), setStatus(), setSubject() | [HL7 FHIR](https://hl7.org/fhir/R4/guidanceresponse.html) |
| 50 | ImagingManifest | ImagingManifestBuilder | setStatus(), setPatient(), setAuthor() | [HL7 FHIR](https://hl7.org/fhir/R4/imagingmanifest.html) |
| 51 | ImagingSelection | ImagingSelectionBuilder | setStatus(), setSubject(), setStudy(), addInstance() | [HL7 FHIR](https://hl7.org/fhir/R4/imagingselection.html) |
| 52 | ImagingStudy | ImagingStudyBuilder | setStatus(), setModality(), setSubject(), setStarted() | [HL7 FHIR](https://hl7.org/fhir/R4/imagingstudy.html) |
| 53 | Immunization | ImmunizationBuilder | setStatus(), setVaccineCode(), setPatient(), setOccurrence() | [HL7 FHIR](https://hl7.org/fhir/R4/immunization.html) |
| 54 | ImmunizationEvaluation | ImmunizationEvaluationBuilder | setStatus(), setPatient(), setDate(), setDoseTarget() | [HL7 FHIR](https://hl7.org/fhir/R4/immunizationevaluation.html) |
| 55 | ImmunizationRecommendation | ImmunizationRecommendationBuilder | setPatient(), setDate(), addRecommendation() | [HL7 FHIR](https://hl7.org/fhir/R4/immunizationrecommendation.html) |
| 56 | Invoice | InvoiceBuilder | setStatus(), setType(), setDate(), setRecipient() | [HL7 FHIR](https://hl7.org/fhir/R4/invoice.html) |
| 57 | Library | LibraryBuilder | setUrl(), setName(), setStatus(), setType() | [HL7 FHIR](https://hl7.org/fhir/R4/library.html) |
| 58 | Linkage | LinkageBuilder | setAuthor(), addItem() | [HL7 FHIR](https://hl7.org/fhir/R4/linkage.html) |
| 59 | List | ListBuilder | setStatus(), setMode(), setCode(), addEntry() | [HL7 FHIR](https://hl7.org/fhir/R4/list.html) |
| 60 | Location | LocationBuilder | setStatus(), setName(), setMode(), setManagingOrganization() | [HL7 FHIR](https://hl7.org/fhir/R4/location.html) |
| 61 | Measure | MeasureBuilder | setUrl(), setName(), setStatus(), setType(), setScoring() | [HL7 FHIR](https://hl7.org/fhir/R4/measure.html) |
| 62 | MeasureReport | MeasureReportBuilder | setStatus(), setMeasure(), setPeriod(), addGroup() | [HL7 FHIR](https://hl7.org/fhir/R4/measurereport.html) |
| 63 | Media | MediaBuilder | setStatus(), setType(), setModality(), setSubject() | [HL7 FHIR](https://hl7.org/fhir/R4/media.html) |
| 64 | Medication | MedicationBuilder | setCode(), setStatus() | [HL7 FHIR](https://hl7.org/fhir/R4/medication.html) |
| 65 | MedicationAdministration | MedicationAdministrationBuilder | setStatus(), setMedication(), setSubject(), setEffectiveDateTime() | [HL7 FHIR](https://hl7.org/fhir/R4/medicationadministration.html) |
| 66 | MedicationDispense | MedicationDispenseBuilder | setStatus(), setMedication(), setSubject(), setWhenPrepared() | [HL7 FHIR](https://hl7.org/fhir/R4/medicationdispense.html) |
| 67 | MedicationRequest | MedicationRequestBuilder | setStatus(), setIntent(), setMedication(), setSubject(), setDosageInstruction() | [HL7 FHIR](https://hl7.org/fhir/R4/medicationrequest.html) |
| 68 | MedicationStatement | MedicationStatementBuilder | setStatus(), setMedication(), setSubject(), setEffectiveDateTime() | [HL7 FHIR](https://hl7.org/fhir/R4/medicationstatement.html) |
| 69 | MessageDefinition | MessageDefinitionBuilder | setUrl(), setName(), setStatus(), setEventCoding() | [HL7 FHIR](https://hl7.org/fhir/R4/messagedefinition.html) |
| 70 | MessageHeader | MessageHeaderBuilder | setEventCoding(), addDestination(), setSender() | [HL7 FHIR](https://hl7.org/fhir/R4/messageheader.html) |
| 71 | MolecularSequence | MolecularSequenceBuilder | setType(), setSubject(), setCoordinate() | [HL7 FHIR](https://hl7.org/fhir/R4/molecularsequence.html) |
| 72 | NutritionOrder | NutritionOrderBuilder | setStatus(), setIntent(), setPatient(), setOrderer() | [HL7 FHIR](https://hl7.org/fhir/R4/nutritionorder.html) |
| 73 | Observation | ObservationBuilder | setStatus(), setCode(), setSubject(), setValue(), addComponent() | [HL7 FHIR](https://hl7.org/fhir/R4/observation.html) |
| 74 | OperationOutcome | OperationOutcomeBuilder | addIssue() | [HL7 FHIR](https://hl7.org/fhir/R4/operationoutcome.html) |
| 75 | Organization | OrganizationBuilder | setName(), setType(), addAddress(), addTelecom() | [HL7 FHIR](https://hl7.org/fhir/R4/organization.html) |
| 76 | Patient | PatientBuilder | setNik(), setName(), setGender(), setBirthDate(), addAddress() | [HL7 FHIR](https://hl7.org/fhir/R4/patient.html) |
| 77 | PaymentNotice | PaymentNoticeBuilder | setStatus(), setRequest(), setResponse(), setCreated() | [HL7 FHIR](https://hl7.org/fhir/R4/paymentnotice.html) |
| 78 | PaymentReconciliation | PaymentReconciliationBuilder | setStatus(), setCreated(), setPeriod(), setRequestor() | [HL7 FHIR](https://hl7.org/fhir/R4/paymentreconciliation.html) |
| 79 | Person | PersonBuilder | setName(), addIdentifier(), setBirthDate() | [HL7 FHIR](https://hl7.org/fhir/R4/person.html) |
| 80 | PlanDefinition | PlanDefinitionBuilder | setUrl(), setName(), setStatus(), addAction() | [HL7 FHIR](https://hl7.org/fhir/R4/plandefinition.html) |
| 81 | Practitioner | PractitionerBuilder | setIdentifier(), setActive(), addName() | [HL7 FHIR](https://hl7.org/fhir/R4/practitioner.html) |
| 82 | PractitionerRole | PractitionerRoleBuilder | setPractitioner(), setOrganization(), setStatus(), addSpecialty() | [HL7 FHIR](https://hl7.org/fhir/R4/practitionerrole.html) |
| 83 | Procedure | ProcedureBuilder | setStatus(), setCode(), setSubject(), setEncounter(), setPerformed() | [HL7 FHIR](https://hl7.org/fhir/R4/procedure.html) |
| 84 | Provenance | ProvenanceBuilder | setActivity(), addAgent(), addEntity() | [HL7 FHIR](https://hl7.org/fhir/R4/provenance.html) |
| 85 | Questionnaire | QuestionnaireBuilder | setUrl(), setName(), setStatus(), addItem() | [HL7 FHIR](https://hl7.org/fhir/R4/questionnaire.html) |
| 86 | QuestionnaireResponse | QuestionnaireResponseBuilder | setStatus(), setQuestionnaire(), setSubject(), addItem() | [HL7 FHIR](https://hl7.org/fhir/R4/questionnaireresponse.html) |
| 87 | RelatedPerson | RelatedPersonBuilder | setPatient(), setName(), setRelationship() | [HL7 FHIR](https://hl7.org/fhir/R4/relatedperson.html) |
| 88 | RequestGroup | RequestGroupBuilder | setStatus(), setIntent(), setSubject(), addAction() | [HL7 FHIR](https://hl7.org/fhir/R4/requestgroup.html) |
| 89 | ResearchDefinition | ResearchDefinitionBuilder | setName(), setStatus(), setExposure() | [HL7 FHIR](https://hl7.org/fhir/R4/researchdefinition.html) |
| 90 | ResearchElementDefinition | ResearchElementDefinitionBuilder | setName(), setType(), setStatus() | [HL7 FHIR](https://hl7.org/fhir/R4/researchelementdefinition.html) |
| 91 | ResearchSubject | ResearchSubjectBuilder | setStatus(), setStudy(), setIndividual() | [HL7 FHIR](https://hl7.org/fhir/R4/researchsubject.html) |
| 92 | RiskAssessment | RiskAssessmentBuilder | setStatus(), setSubject(), setOccurrence() | [HL7 FHIR](https://hl7.org/fhir/R4/riskassessment.html) |
| 93 | RiskEvidenceSynthesis | RiskEvidenceSynthesisBuilder | setName(), setStatus(), setRiskOutcome() | [HL7 FHIR](https://hl7.org/fhir/R4/riskevidencesynthesis.html) |
| 94 | Schedule | ScheduleBuilder | setActive(), setServiceCategory(), addActor() | [HL7 FHIR](https://hl7.org/fhir/R4/schedule.html) |
| 95 | SearchParameter | SearchParameterBuilder | setUrl(), setName(), setStatus(), setType(), setExpression() | [HL7 FHIR](https://hl7.org/fhir/R4/searchparameter.html) |
| 96 | ServiceRequest | ServiceRequestBuilder | setStatus(), setIntent(), setCode(), setSubject() | [HL7 FHIR](https://hl7.org/fhir/R4/servicerequest.html) |
| 97 | Slot | SlotBuilder | setSchedule(), setStatus(), setStart(), setEnd() | [HL7 FHIR](https://hl7.org/fhir/R4/slot.html) |
| 98 | Specimen | SpecimenBuilder | setAccessionIdentifier(), setType(), setSubject() | [HL7 FHIR](https://hl7.org/fhir/R4/specimen.html) |
| 99 | Substance | SubstanceBuilder | setStatus(), addCategory(), setCode(), setDescription() | [HL7 FHIR](https://hl7.org/fhir/R4/substance.html) |
| 100 | SubstanceNucleicAcid | SubstanceNucleicAcidBuilder | setSequenceType(), addNucleotideFlour() | [HL7 FHIR](https://hl7.org/fhir/R4/substancenucleicacid.html) |
| 101 | SubstancePolymer | SubstancePolymerBuilder | setClass(), addMonomerSet() | [HL7 FHIR](https://hl7.org/fhir/R4/substancepolymer.html) |
| 102 | SubstanceProtein | SubstanceProteinBuilder | setSequenceType(), setFirstDisulfideBridge() | [HL7 FHIR](https://hl7.org/fhir/R4/substanceprotein.html) |
| 103 | SubstanceSourceMaterial | SubstanceSourceMaterialBuilder | setType(), setFamily(), setPartDescription() | [HL7 FHIR](https://hl7.org/fhir/R4/substancesourcematerial.html) |
| 104 | SubstanceSpecification | SubstanceSpecificationBuilder | setName(), setType(), setMoiety() | [HL7 FHIR](https://hl7.org/fhir/R4/substancespecification.html) |
| 105 | Subscription | SubscriptionBuilder | setStatus(), setType(), setChannel() | [HL7 FHIR](https://hl7.org/fhir/R4/subscription.html) |
| 106 | SupplyDelivery | SupplyDeliveryBuilder | setStatus(), setType(), setPatient(), setOccurrence() | [HL7 FHIR](https://hl7.org/fhir/R4/supplydelivery.html) |
| 107 | SupplyRequest | SupplyRequestBuilder | setStatus(), setItem(), setQuantity(), setRequester() | [HL7 FHIR](https://hl7.org/fhir/R4/supplyrequest.html) |
| 108 | Task | TaskBuilder | setStatus(), setIntent(), setPriority(), setOwner() | [HL7 FHIR](https://hl7.org/fhir/R4/task.html) |
| 109 | TestReport | TestReportBuilder | setStatus(), setTestScript(), setResult() | [HL7 FHIR](https://hl7.org/fhir/R4/testreport.html) |
| 110 | TestScript | TestScriptBuilder | setUrl(), setName(), setStatus(), addMetadata() | [HL7 FHIR](https://hl7.org/fhir/R4/testscript.html) |
| 111 | VerificationResult | VerificationResultBuilder | setStatus(), addAttestation() | [HL7 FHIR](https://hl7.org/fhir/R4/verificationresult.html) |
| 112 | VisionPrescription | VisionPrescriptionBuilder | setStatus(), setCreated(), setPatient(), addLensSpecification() | [HL7 FHIR](https://hl7.org/fhir/R4/visionprescription.html) |