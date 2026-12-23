# MyVisit — Your appointment, your questions

**Live app:** https://hannahstarkman.github.io/FHIR/  
**Launch page:** https://hannahstarkman.github.io/FHIR/launch.html  
**Repository:** https://github.com/hannahstarkman/FHIR

MyVisit is an educational, patient-facing **SMART on FHIR R4** application. It uses synthetic patient records to help patients review health information and create a visit-preparation checklist. Purple/lavender cards organize available test results, prescriptions, recorded conditions, allergies, immunizations, and optional appointments. Users may add items to a personal checklist, write questions, and print a focused visit-preparation sheet containing only their name, selected discussion items, and written questions.

## Launch instructions — start here

1. Open https://hannahstarkman.github.io/FHIR/ .
2. Select **View my records**. This opens `launch.html`.
3. The app starts a **patient-standalone launch** against the **SMART Health IT R4 sandbox** at `https://launch.smarthealthit.org`; no manual server settings or credentials are required for the default simulated patient flow.
4. Complete the sandbox's synthetic patient selection/authorization screens when prompted.
5. The browser returns to `index.html`. A successful launch shows the selected synthetic patient's details, FHIR data cards, and the My appointment preparation area.
6. Choose **Add to visit prep** beside a record, enter questions, and select **Print / save my prep sheet** to print only the patient's name, chosen items, and any written questions (not the entire dashboard).
7. Optional: select **Create sharing link + QR code**, then open the resulting viewer link to test synthetic-data sharing. This relies on an external demonstration API and may not always be available.
8. To start again, use **Start over**.

A hosting check is also available at https://hannahstarkman.github.io/FHIR/health.html .

## Requirement 1 — Working app and purpose

**Intended user:** patients preparing for appointments. **Problem:** records are spread across sections and patients can forget important questions. **Main improvement over the original starter:** a styled patient-friendly appointment-preparation workflow that lets the patient select specific record items, add free-text questions, and print a personalized checklist showing only the patient's name, selected items, and questions. The app is not a diagnosis, treatment, triage, or clinical decision-support tool.

## Requirement 2 — FHIR data retrieval and use

After authorization, `FHIR.oauth2.ready()` supplies a client with patient context. `client.patient.id` identifies the authorized patient. `client.patient.read()` retrieves the Patient resource. The `search(client,type,patientId,...)` helper requests `Condition?patient=<id>`, `MedicationRequest?patient=<id>`, `Observation?patient=<id>`, and optional `Appointment?patient=<id>`, `AllergyIntolerance?patient=<id>`, and `Immunization?patient=<id>`, with `_count=50`; it reads the first returned Bundle page. The resource cards show:

| Resource | Fields used |
| --- | --- |
| Patient | Name and birth date |
| Observation | Code/name, valueQuantity or valueString, effectiveDateTime/issued, status |
| MedicationRequest | Medication name, dosageInstruction text or basic structured dose/frequency, status |
| Condition | Condition code and clinicalStatus |
| Appointment (optional) | Start, status, and reasonCode when available |
| AllergyIntolerance | Allergy or intolerance name, clinical status, and documented reactions |
| Immunization | Vaccine name, occurrence date, and status |

Selecting **Add to visit prep** copies a short display label to the browser-side checklist; it **does not modify** the server's FHIR data.

## Requirement 3 — SMART workflow and settings

- **Launch type:** patient-standalone. `launch.html` constructs a SMART Health IT R4 simulation issuer. An incoming `iss` query parameter can override the default through the SDK.
- **FHIR base URL (`iss`):** a sandbox URL built with `https://launch.smarthealthit.org/v/r4/sim/` and terminating in `/fhir`. The SMART JavaScript client uses the issuer's SMART discovery/metadata to find authorization and token endpoints.
- **Client ID:** `my_web_app` identifies this public browser application; it is **not** a client secret or access token.
- **Scopes:** `launch/patient` asks for patient context; `openid` and `fhirUser` request identity context; `patient/Patient.read`, `patient/Condition.read`, `patient/MedicationRequest.read`, `patient/Observation.read`, `patient/Appointment.read`, `patient/AllergyIntolerance.read`, and `patient/Immunization.read` ask to read corresponding patient-scoped resources. Granted scopes can differ from requested scopes and the server may not support Appointment.
- **Redirect URI:** `index.html` is resolved against the site URL; production registrations require this to match the registered redirect URI.
- **Starting authorization:** `FHIR.oauth2.authorize({...})` starts browser redirect to the sandbox authorization endpoint.
- **Completing authorization:** `FHIR.oauth2.ready()` processes the redirect with an authorization code and has the SDK perform the access-token exchange as required, returning an authorized client. `client.patient.id` and SDK requests use the authorized patient's context and access token.

Never display a real authorization code, bearer token, or browser session storage values in recordings.

## Requirement 4 — Accuracy, missing data, limitations

Cards show recorded fields without inventing missing values. Unavailable results are labelled **No information is available for this section right now**, not interpreted as the patient having no conditions or no medication. If the optional Appointment request fails, its card indicates appointment information is unavailable. The same approach is used when allergy or immunization retrieval fails. An absent medication dosage is labelled as not recorded. MedicationRequest records are prescriptions, **not** proof of patient adherence. Observation values are shown as recorded, without normal/abnormal judgement. The app displays up to 12 items per card and reads only the first result Bundle page, so it is not a complete longitudinal record. Dates are shown in the browser's local timezone when a time is present.

## Requirement 5 — Responsible development

All demonstrations must use **synthetic records from the SMART Health IT sandbox**. This is a public browser client and does not embed a client secret. Tokens are managed by the SMART JavaScript SDK during the browser session; do not put tokens, passwords, secrets, or sensitive screenshots into GitHub or the YouTube video. The checklist and questions are local to the page and not saved to the FHIR server. This demo has not been validated for clinical use. Authorization and FHIR endpoint availability depend on the sandbox.

## Requirement 6 — Kill the Clipboard (optional, implemented as demo)

The app retrieves **AllergyIntolerance** and **Immunization** resources for display and inclusion in the optional **SMART Health Link** workflow when available. A blank allergy or immunization list is not proof of absence. The original sharing workflow is retained. `ipsBundle(data)` assembles a FHIR document-style patient summary from retrieved synthetic resources, including available allergy and immunization records; `createHealthLink(data)` encrypts the document, uploads encrypted content to the external `api.vaxx.link` demonstration service, and creates a viewer URL and QR code via `drawQr()`. The recipient can open the viewer link to access a structured summary, potentially reducing repeated manual transcription during an intake workflow.

**Important:** link-based sharing is a demonstration, not production authorization or a clinically validated IPS implementation. A sharing link can grant access to the underlying synthetic information, so do not use real patient data. Availability of the external demo host/viewer is not guaranteed. The appointment-prep checklist and typed questions are **not** included in the shared FHIR summary.

## Files

- `index.html` — dashboard, SMART redirect completion, authorized FHIR reads, prep checklist, optional sharing.
- `launch.html` — standalone launch and SMART public client settings.
- `health.html` — hosting check.
- `.nojekyll` — GitHub Pages hosting support.
- `README.md` — launch guide and recording requirement explanations.

## Recording checklist (10:00 maximum)

1. Show the working app and its patient-facing purpose, features, and change from the starter.
2. Show the selected synthetic patient and explain the FHIR queries and resources in `index.html`.
3. Open `launch.html` and identify launch type, issuer, client ID, scopes, redirect URI, and `FHIR.oauth2.authorize()`. Then show `FHIR.oauth2.ready()` in `index.html` and explain code → token → authorized FHIR requests.
4. Demonstrate empty data and discuss precision and limitations.
5. Explain synthetic data, secrets, browser tokens, and what is not clinically supported.
6. Generate a synthetic-data sharing link / QR, and open it in the recipient viewer if the external demo service is functioning.

The README supports the recording; it does not replace the live demonstrations.
