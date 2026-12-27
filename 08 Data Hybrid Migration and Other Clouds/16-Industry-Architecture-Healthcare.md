# 16 Industry architecture: healthcare

**Step 128 of 219** · [Stage 8: Data, hybrid, migration and other clouds](../LEARNING-PATH.md#stage-8-data-hybrid-migration-and-other-clouds) · about 3 h

> Information reflects December 2026. Azure first.

## 1. Title and learning goals
You will be able to:
- Explain how hospital systems exchange data: HL7 v2, FHIR and DICOM.
- Design access that protects patients **and** works in an emergency.
- Use Azure Health Data Services, and know which older service has ended.
- Recognise when software becomes a medical device.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[Compliance in practice: DPDP, GDPR, PCI DSS and HIPAA](14-Compliance-in-Practice-DPDP-GDPR-PCI-DSS-and-HIPAA.md) and [OAuth 2.0, OIDC, access control](../04%20APIs%20Identity%20and%20Security/05-OAuth2-OIDC-and-Access-Control.md).

## 4. Why
A patient comes to the emergency room, unconscious. Her allergy to penicillin is recorded, but in the system of another department, under her maiden name.

In healthcare, two risks stand opposite each other. If too many people see the data, privacy is lost. If the right person does **not** see it, someone may die. An architect who thinks only of the first risk builds a dangerous system.

## 5. What it is
**Plain language.** Healthcare architecture connects many separate systems so that the right person sees the right information about the right patient, in time, and so that every look is recorded.

**Analogy.** A relay race with many runners: reception, laboratory, X-ray, ward, pharmacy. The baton is the patient's information. Most mistakes happen when it is handed over.

**Who speaks which language?**

| Standard | For | Looks like |
|---|---|---|
| **HL7 v2** | Messages between hospital systems, in use for decades | Lines of text with vertical bars between the fields |
| **FHIR** (say "fire") | Modern exchange over the web | REST and JSON with *resources* such as `Patient` |
| **DICOM** | Images: X-ray, CT, MRI | Large files with image and details |
| Code lists: ICD, SNOMED CT, LOINC | Diagnoses, terms, laboratory values | Codes, so that "sugar" means the same everywhere |

**Important FHIR resources:** `Patient`, `Encounter` (a visit), `Observation` (a measurement), `Condition`, `MedicationRequest`, `AllergyIntolerance`, `Consent`.

## 6. How it works
![Animated diagram: One view of the patient, many systems behind it](../images/08-16-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    H["Hospital systems: HL7 v2"]
    L["Laboratory: results"]
    T["Translate: units and codes"]
    I["Patient index: who is who?"]
    F["FHIR service: common store"]
    D["Doctor: portal"]
    A["Access record: every look"]
    H -->|"1. The old systems send as they always did"| T
    L -->|"2. Units and codes are checked here"| T
    T -->|"3. The index finds the right patient"| I
    T -->|"4. The result is stored as a FHIR resource"| F
    F -->|"5. The doctor sees one picture"| D
    D -->|"6. Every look is written down"| A
```

</details>

*Translate at the edge. The old systems stay.*

### Why identity is the hardest part
The same person has a number in each system. The names are written differently, change after a marriage, or are missing in an emergency. A *master patient index* links the numbers. The rule is the same as for customers, only stricter: **linking two different people is far more dangerous than missing a link.** See [Data mesh, data contracts and master data](02-Data-Mesh-Data-Contracts-and-Master-Data.md).

### Access with a door for emergencies
| Level | Who | Example |
|---|---|---|
| Normal | The team that is treating the patient now | Ward 3 sees its patients |
| Sensitive | Extra protection | Psychiatry, HIV, staff as patients |
| **Break glass** | Any doctor, in an emergency, with a reason | Access at once, **checked afterwards** |

"Break glass" means: the door opens immediately, but it is loud. A reason is required, the privacy officer is informed, and somebody looks at each case.

## 7. Need and when to use it
**Use FHIR for** new interfaces, patient apps and exchange with other organisations.

**Leave HL7 v2 where it works.** Hospitals have hundreds of such connections. Translate at the edge instead of replacing everything.

**Is it a medical device?** Software that shows a value usually is not. Software that **suggests a diagnosis or a dose** can be one, and then needs an approval. Ask **before** the first line of code. This changes the time and cost completely.

## 8. Alternatives comparison
| Need | Azure | AWS | GCP | Open source |
|---|---|---|---|---|
| FHIR server | Azure Health Data Services | HealthLake | Cloud Healthcare API | HAPI FHIR |
| Images | DICOM service in the same product | HealthImaging | Cloud Healthcare API | Orthanc |
| HL7 v2 messages | Logic Apps, Functions, partners | Partners | Cloud Healthcare API | Mirth Connect (check licence) |
| Removing identities | De-identification service | Comprehend Medical with own rules | Sensitive Data Protection | Presidio |
| Data from devices | IoT Hub, Event Hubs, MedTech service | IoT Core | Pub/Sub | n/a |

**Status, checked December 2026.** The older *Azure API for FHIR* **ended on 30 September 2026**. Use *Azure Health Data Services*. Not every part exists in every region, so check before you design.

## 9. How to use it (hands-on, Azure first)
**Goal:** understand a FHIR resource and an access decision.
```python
from datetime import datetime

observation = {
    "resourceType": "Observation", "status": "final",
    "code": {"coding": [{"system": "http://loinc.org", "code": "8867-4", "display": "Heart rate"}]},
    "subject": {"reference": "Patient/p-17"},
    "valueQuantity": {"value": 128, "unit": "beats/minute"},
}
treating = {"p-17": {"dr.rao"}, "p-20": {"dr.lee"}}
audit = []


def read(user, role, resource, reason=None):
    patient = resource["subject"]["reference"].split("/")[1]
    if user in treating.get(patient, set()):
        decision = "allowed: treating team"
    elif role == "doctor" and reason:
        decision = "allowed: BREAK GLASS, will be reviewed"
    else:
        decision = "refused"
    audit.append((datetime(2026, 12, 27, 3, 14).isoformat(), user, patient, decision, reason))
    return decision


print(read("dr.rao", "doctor", observation))
print(read("clerk.kim", "clerk", observation, "curious"))
print(read("dr.lee", "doctor", observation))
print(read("dr.lee", "doctor", observation, "emergency room, unconscious"))
print("to review:", sum("BREAK" in line[3] for line in audit), "of", len(audit), "records")
```
```text
allowed: treating team
refused
refused
allowed: BREAK GLASS, will be reviewed
to review: 1 of 4 records
```
**Notice:** refusals are recorded too. Somebody who tries again and again is a signal.

**In Azure**
1. Create a workspace for Health Data Services and in it a FHIR service, in the permitted region.
2. Give access through Entra ID roles; add your own checks for the treating team in front of it.
3. Ask `GET /Patient/p-17/$everything` with synthetic data only.
4. Send the access records to a place where administrators cannot change them.

Use generated patients for tests, for example from *Synthea*. **Never use real ones.**

## 10. Architecture patterns and a reference scenario
**Reference scenario.** Three clinics want one view of each patient. The systems stay. An integration layer receives HL7 v2 messages, translates them into FHIR and stores them in a common FHIR service. A patient index links the numbers. The doctor's portal and the patient app read from there. Images stay in the archive, and only a link is in the FHIR data.

### Worked failure walkthrough: the missing unit
![Animated diagram: The same sugar, two numbers](../images/08-16-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    A["Laboratory A: 97 mg/dL"]
    B["Laboratory B: 5.4 mmol/L"]
    T["Translation: unit left out"]
    P["Portal: yesterday 97, today 5.4"]
    N["Nurse: that cannot be right"]
    R["Repair: unit is required"]
    A -->|"1. Two laboratories use different units"| T
    B -->|"2. The new laboratory measures in mmol/L"| T
    T -.->|"3. The unit is lost on the way"| P
    P -->|"4. A person compares it with the patient"| N
    N -->|"5. Results without a unit now go to a person"| R
```

</details>

*No system reported an error. A nurse noticed it.*

1. **What happened.** A new laboratory was connected. Its glucose results appeared in the doctor's portal.
2. **Signal.** A nurse is surprised: "This patient has a value of 5.4, but yesterday it was 97. She looks fine."
3. **Why.** One laboratory reports in mmol/L, and the other in mg/dL. The translation had passed on the number and left out the unit. **5.4 mmol/L and 97 mg/dL are the same.**
4. **Contain.** Hide the new laboratory's results in the portal at once, inform the wards by telephone, and use the paper reports.
5. **Fix.** The unit becomes a required field, with a common code list (*UCUM*). A result without a unit is not displayed but goes to a person.
6. **Prevent.** Tests with doctors and real cases, before connecting. A plausibility check: does the value fit the last ones?

**The lesson:** technically, everything had worked. No error, no alert. In this industry you must test the **meaning**, not only the transmission.

**A second failure: security that blocks.** After an audit, the emergency access was switched off. Two weeks later a doctor lost eight minutes. **Rule:** never remove the emergency door. Improve the checks behind it.

## 11. Well-Architected view
| Pillar | Particular importance |
|---|---|
| Reliability | Paper or read-only copies when systems fail; practised |
| Security | Narrow access, emergency door, every look recorded |
| Cost optimization | Images are large: archive them in levels |
| Operational excellence | Clinical staff take part in tests and releases |
| Performance efficiency | A doctor has seconds, not minutes |

## 12. Security, governance and cost
- **Which law?** GDPR counts health data as specially protected. HIPAA applies in the USA. In India, look at DPDP and the rules of the national health programme ABDM (verify).
- **HIPAA in Azure:** the contract (BAA) is part of Microsoft's terms for covered services. It does not make your application compliant by itself.
- **Removing the name is not enough.** Date of birth, postcode and a rare disease can identify a person.
- **AI in healthcare:** a person decides, the source is visible, and errors have a reporting path.
- **Cost drivers:** storage of images, number of FHIR calls, long storage periods. Check current pricing.

## 13. Common pitfalls and anti-patterns
| Mistake | What happens | Better |
|---|---|---|
| Transferring numbers without units | Danger for patients | Unit and code are required |
| No emergency access | Treatment is delayed | Break glass with a check |
| Real patients in the test system | A data protection incident | Synthetic data |
| Replacing all HL7 v2 interfaces | Years without benefit | Translate at the edge |
| Asking about medical device rules at the end | No permission to go live | In the first week |

## 14. Solution Architect decision lens
**Trade-offs.** Privacy against availability in an emergency. One shared copy against data that stays at its source.

**Ask:** What happens if this value is wrong, or missing? Who must see it at 3 a.m.? How do we work when it fails? Is this a medical device?

**Checklist:**
- [ ] A patient index with a rule for doubtful cases.
- [ ] Units and codes required in every interface.
- [ ] Emergency access with a review of each case.
- [ ] A plan for failures, practised with the wards.
- [ ] Legal status of the software clarified.
- [ ] Only synthetic data outside production.

## 15. Glossary
- **HL7 v2:** an older, very common message format between hospital systems.
- **FHIR:** a modern standard for exchanging health data over the web.
- **Resource:** a building block in FHIR, such as a patient or a measurement.
- **DICOM:** the standard for medical images.
- **LOINC, SNOMED CT, ICD:** code lists for laboratory values, medical terms and diagnoses.
- **UCUM:** a code list for units.
- **EHR (electronic health record):** the digital patient file.
- **Master patient index:** links the different numbers of one patient.
- **Break glass:** emergency access that opens at once and is checked afterwards.
- **De-identification:** removing details that point to a person.
- **Synthetic data:** invented data that looks real.
- **Medical device software:** software with a medical purpose that needs an approval.
- **ABDM:** India's national programme for digital health.

## 16. Self-check questions and an exercise
1. What is the difference between HL7 v2 and FHIR?
2. Why should emergency access not be switched off?
3. A laboratory value arrives without a unit. What does the system do?
4. Is data without names automatically anonymous?

**Exercise.** Design access for a hospital's own employees when they are patients there. What is different, and why?

**Answers.** 1) HL7 v2 sends messages with bars between systems. FHIR offers resources over the web. 2) Because a missing piece of information can be fatal. The check happens afterwards. 3) It does not display it, and gives it to a person. 4) No, combinations can identify someone. Exercise, one good answer: the file is marked as sensitive. Only the treating team sees it, colleagues do not, not even from the same ward. Every access is reviewed the next day. Emergency access remains possible. The reason: curiosity is the most common misuse inside a hospital.

## 17. Further reading
- [HL7 FHIR](https://hl7.org/fhir/) (HL7, verify).
- [Azure Health Data Services](https://learn.microsoft.com/azure/healthcare-apis/healthcare-apis-overview) (Microsoft Learn, verify).
- [Synthea: synthetic patients](https://synthetichealth.github.io/synthea/) (verify).
- [HIPAA and Azure](https://learn.microsoft.com/azure/compliance/offerings/offering-hipaa-us) (Microsoft Learn).

## 18. Gaps identified and filled
**Also covered:** an access decision with an emergency door in code, and a result with a missing unit. The Python example was run. No FHIR service was created. This document is not medical or legal advice.
**Verify:** regional availability, medical device rules in your country, and all legal duties.

---
**Previous:** [Industry architecture: financial services](15-Industry-Architecture-Financial-Services.md) · **Next:** [Industry architecture: public sector](17-Industry-Architecture-Public-Sector.md) · [Learning path](../LEARNING-PATH.md)
