# MyVisit — Your appointment, your questions

**Live app:** https://hannahstarkman.github.io/FHIR/  
**Launch page:** https://hannahstarkman.github.io/FHIR/launch.html  
**Repository:** https://github.com/hannahstarkman/FHIR

MyVisit is an educational, patient-facing **SMART on FHIR R4** application. It uses synthetic patient records to help patients review health information and create a visit-preparation checklist. Purple/lavender cards organize available test results, prescriptions, recorded conditions, allergies, immunizations, and optional appointments. Users may add items to a personal checklist, write questions, and print a focused visit-preparation sheet containing only their name, selected discussion items, and written questions.

## Launch instructions — start here

1. Open https://hannahstarkman.github.io/FHIR/ .
2. Select **View my records**. This opens `launch.html`.
3. The app starts a **patient-standalone SMART launch** through the **SMART Health IT R4 sandbox**. The public default launch configuration is in `launch.html`: client ID `my_web_app`, issuer built from `https://launch.smarthealthit.org/v/r4/sim/` and ending in `/fhir`, read scopes for seven resources, and redirect URI `index.html`. **There are no configuration values to enter manually for this default flow**, and no real credentials or patient data are required.
4. On the sandbox's **Patient Login** screen, select a synthetic patient (for the demonstrated use case, **Abdul Koepp**). On **Authorize App Launch**, review the requested permissions and select **Approve**.
5. The browser returns to `index.html`. A successful launch shows the selected synthetic patient's name and birth date; cards for recent results, prescribed medications, conditions, allergies, immunizations, and available appointments; plus **My appointment preparation** and **Share your health summary**. Some cards may report that no information is available.
6. Select **Add to visit prep** beside one or more records. The selected card darkens and shows **Added to visit prep**. Enter a question in **My own questions or concerns**, then select **Print / save my prep sheet**. The print preview contains only the patient's name, selected discussion items, and written questions—not the entire dashboard. Choose **Save as PDF** in the browser print dialog if desired.
7. To demonstrate **Kill the Clipboard**, select **Create sharing link + QR code**. Copy/open the resulting viewer URL (or scan the QR code) to view the structured **synthetic** health summary. This depends on an external demonstration service and viewer; do not use real patient data.
8. To return to the homepage, select **Start over**. If the browser retains a prior login, use a fresh/private browser session to show the authorization sequence again.

A hosting check is also available at https://hannahstarkman.github.io/FHIR/health.html .

## Requirement 1 — Working app and purpose

**Intended user:** patients preparing for appointments. **Problem:** records are spread across sections and patients can forget important questions. **Main improvement over the original starter:** a styled patient-friendly appointment-preparation workflow that lets the patient select specific record items, add free-text questions, and print a personalized checklist showing only the patient's name, selected items, and questions. The app is not a diagnosis, treatment, triage, or clinical decision-support tool.

## Requirement 2 — FHIR data retrieval and use

After authorization, `FHIR.oauth2.ready()` completes the SMART redirect flow and supplies an authorized client with patient context. `client.patient.id` identifies the authorized patient. `client.patient.read()` retrieves the Patient resource. The `search(client,type,patientId,...)` helper requests `Condition?patient=<id>`, `MedicationRequest?patient=<id>`, `Observation?patient=<id>`, and additionally `Appointment?patient=<id>`, `AllergyIntolerance?patient=<id>`, and `Immunization?patient=<id>`, with `_count=50`; it reads the first returned Bundle page. The resource cards show:

| Resource | Fields used |
| --- | --- |
| Patient | Name and birth date |
| Observation | Code/name, valueQuantity or valueString, effectiveDateTime/issued, status |
| MedicationRequest | Medication name, dosageInstruction text or basic structured dose/frequency, status |
| Condition | Condition code and clinicalStatus |
| Appointment (optional) | Start, status, and reasonCode when available |
| AllergyIntolerance | Allergy or intolerance name, clinical status, and documented reactions |
| Immunization | Vaccine name, occurrence date, and status |

Selecting **Add to visit prep** copies a short display label to the browser-side checklist and changes the card's colour; it **does not modify** the server's FHIR data. `showSummary()` formats retrieved resources for display; `renderGroup()` creates the record cards; `buildPrintSheet()` creates the separate, patient-selected print view. The printout is **not** the shared FHIR document.

## Requirement 3 — SMART workflow and settings

- **Launch type:** patient-standalone. The user opens the public homepage and chooses **View my records**. `launch.html` defines simulation launch options, including mode `3` for patient-standalone, and constructs the default SMART Health IT R4 issuer. A launch supplied by an external SMART launcher may provide its own issuer context.
- **FHIR base URL (`iss`):** `sandboxIss` is built from `https://launch.smarthealthit.org/v/r4/sim/`, encoded simulation options, and `/fhir`. This is passed to `FHIR.oauth2.authorize()`. The **fhirclient 3.0.1** JavaScript SDK uses SMART discovery/metadata associated with the FHIR server to determine the authorization and token endpoints.
- **Client ID:** `my_web_app` identifies this public browser application; it is **not** a client secret or access token.
- **Scopes:** `launch/patient` requests patient context; `openid` requests OpenID Connect identity information; `fhirUser` requests the FHIR identity of the signed-in user. `patient/Patient.read`, `patient/Condition.read`, `patient/MedicationRequest.read`, `patient/Observation.read`, `patient/Appointment.read`, `patient/AllergyIntolerance.read`, and `patient/Immunization.read` request patient-scoped read permission for each named resource. These scopes do not request write access. The authorization server can grant fewer or different permissions than requested; resource availability also varies by patient and server.
- **Redirect URI:** `index.html` resolves to `https://hannahstarkman.github.io/FHIR/index.html`, the browser's destination after authorization. The redirect must match what the authorization server accepts for this public client.
- **Starting authorization:** `FHIR.oauth2.authorize({...})` starts browser redirect to the sandbox authorization endpoint.
- **Completing authorization:** After the patient approves, the authorization server redirects to `index.html` with an authorization code and state. `FHIR.oauth2.ready()` validates/processes this return and uses the SDK to exchange the code for an access token. `client.patient.id` identifies the selected patient; `client.patient.read()` and `client.request()` use the resulting authorized client to access patient-scoped FHIR data. The browser code never embeds a client secret.

**Code locations for the demonstration:** `launch.html` lines 16–42 (`launchOptions`, `sandboxIss`, client ID, scopes, redirect and `authorize()`); `index.html` line 78 (`ready()`), lines 84–94 (patient context and FHIR requests), and lines 95–128 (presentation). Line numbers correspond to the submission version and may change if code is edited. Never display authorization codes, bearer tokens, or browser session storage values in recordings.

## Requirement 4 — Accuracy, missing data, limitations

Cards show recorded fields without inventing missing values. Unavailable results are labelled **No information is available for this section right now**, not interpreted as the patient having no conditions or no medication. If the optional Appointment request fails, its card indicates appointment information is unavailable. The same approach is used when allergy or immunization retrieval fails. An empty list is **not** evidence that a patient has no allergies or has never been immunized. An absent medication dosage is labelled as not recorded. MedicationRequest records are prescriptions, **not** proof of patient adherence. Observation values are shown as recorded, without normal/abnormal judgement. The app displays up to 12 items per card and reads only the first result Bundle page, so it is not a complete longitudinal record. Dates are shown in the browser's local timezone when a time is present.

## Requirement 5 — Responsible development

All demonstrations must use **synthetic records from the SMART Health IT sandbox**. This is a public browser client and does not embed a client secret. Tokens are managed by the SMART JavaScript SDK during the browser session; do not put tokens, passwords, secrets, or sensitive screenshots into GitHub or the YouTube video. The checklist and questions are held in browser-page memory and not written to the FHIR server; refreshing or ending the page session can lose them. This demo has not been validated for clinical use. Authorization and FHIR endpoint availability depend on the sandbox.

## Requirement 6 — Kill the Clipboard (optional, implemented as demo)

The app retrieves **AllergyIntolerance** and **Immunization** resources for display and inclusion in the **SMART Health Link** workflow when available. A blank allergy or immunization list is not proof of absence. The original sharing workflow is retained. For the demonstrated synthetic patient Abdul Koepp, the recipient viewer was opened successfully in a browser during testing. `ipsBundle(data)` assembles a FHIR document-style patient summary from retrieved synthetic resources, including available allergy and immunization records; `createHealthLink(data)` encrypts the document, uploads encrypted content to the external `api.vaxx.link` demonstration service, and creates a viewer URL and QR code via `drawQr()`. The recipient can open the viewer link to access a structured summary, potentially reducing repeated manual transcription during an intake workflow.

**Important:** this is an **IPS-style FHIR document** for demonstration, not a validated, fully conformant IPS implementation. It does not include Appointment data, the visit-preparation checklist, or typed questions. If a query failed, the sharing function currently treats unavailable allergy/immunization results as empty collections, which should **not** be interpreted as confirmed absence. Link-based sharing is not production authorization. The encrypted document is hosted by an external public demo service and the shareable URL embeds decryption material, so anyone with the complete URL may read the synthetic data. Do not use real patient data. Availability of the external demo host/viewer is not guaranteed. The appointment-prep checklist and typed questions appear only in the separate printable sheet. Future improvements include explicit unavailable-section handling in the shared document, formal IPS validation, and a production-grade sharing and consent flow.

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
