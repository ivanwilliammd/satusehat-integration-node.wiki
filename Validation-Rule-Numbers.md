# Validation Rule Numbers

Source: Dokumen Kamus Rule Number (Error Code).xlsx — Sheet: V2.0  
Total entries: 657  
Documentation: https://satusehat.kemkes.go.id/platform/docs/id/api-catalogue/validasi/list-response/

---

## Common Response Patterns

### 1. Found Duplicate Resource
```
{ "resourceType": "OperationOutcome", "issue": [{ "severity": "error", "code": "duplicate", "details": { "text": "Found duplicate resource: Encounter" } }] }
```
**Fix**: Check if resource already exists before posting.

### 2. Code Not Found
```
{ "details": { "text": "Code not found: 'xxx' in system: http://terminology.hl7.org/CodeSystem/v3-ActCode (RuleNumber: 10001)" } }
```
**Fix**: Use codesystem/valueset from SATUSEHAT/FHIR HL7 standards.

### 3. Invalid DateTime Format
`YYYY-MM-DDThh:mm:ss+00:00`. UTC +00 timezone required. WIB subtract 7h, WITA subtract 8h, WIT subtract 9h.

### 4. Missing Required Field
```
{ "details": { "text": "Field 'identifier' is required (RuleNumber: 10303)" } }
```

### 5. Invalid Reference
```
{ "details": { "text": "Reference 'Encounter/xxx' could not be resolved (RuleNumber: 10401)" } }
```

### 6. Invalid NIK
```
{ "details": { "text": "NIK is not valid: 3312345678901234 (RuleNumber: 10101)" } }
```
**Fix**: Valid 16-digit NIK, last digit is mod 11 checksum.

### 7. Invalid IHS Number
```
{ "details": { "text": "IHS Number not found: xxx (RuleNumber: 10402)" } }
```

---

## Rule Number Ranges

| Range | Category |
|-------|----------|
| 10xxx | Patient — NIK, identifier, demographics |
| 11xxx | Practitioner — Nakes ID, specialty |
| 12xxx | Organization — ID, type, structure |
| 13xxx | Location — ID, status, managing org |
| 14xxx | Encounter — class, status, patient ref |
| 15xxx | Observation — code, value, effective date |
| 16xxx | Condition — code, clinical status |
| 17xxx | Procedure — KPTL code, status, performer |
| 18xxx | MedicationRequest — KFA code, dosage |
| 20xxx | Bundle — reference resolution, entry order |
| 30xxx | Terminology — code validation against valueset |

---

## Common Rule Numbers

| RuleNumber | Path | Description | Fix |
|-----------|------|-------------|-----|
| 10101 | Patient.identifier | Invalid NIK checksum | Valid 16-digit NIK |
| 10103 | Patient.identifier | Missing NIK identifier | Add system `http://sys-ids.kemkes.go.id/nik` |
| 10201 | Practitioner.identifier | Invalid Nakes ID | Valid Nakes ID |
| 10301 | Organization.identifier | Missing Organization ID | Add org identifier |
| 10401 | [resource].encounter | Encounter not found | Create Encounter first |
| 10402 | [resource].subject | Patient IHS not found | GET Patient for valid IHS |
| 10501 | Observation.code | Code not in valueset | SATUSEHAT terminology |
| 10601 | Condition.code | ICD-10 not found | Valid ICD-10 from SATUSEHAT |
| 10701 | Procedure.code | KPTL not found | Valid KPTL from SATUSEHAT |
| 10801 | Medication.code | KFA not found | Valid KFA from SATUSEHAT |
| 20001 | Bundle.entry | Reference resolution failed | Ensure refs exist |

**Note**: Full 657-rule validation available in PHP `SSValidationError` class. Node/Go/Python validate basic format rules only.
