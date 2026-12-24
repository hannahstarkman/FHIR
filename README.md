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

After authorization, `FHIR.oauth2.ready()` completes the SMART redirect flow and supplies an authorized client with patient context. `client.patient.id` identifies the authorized patient. `client.patient.read()` retrieves the Patient resource. The `search(client,type,patientId,...)` helper requests `Condition?patient=<id>`, `MedicationRequest?patient=<id>`, `Observation?patient=<id>`, and additionally `Appointment?patient=<id>`, `AllergyIntolerance?patient=<id>`, and `Immunization?patient=<id>`, with `_count=50`; it reads the first returned Bundle page. For each resource type, the table shows an actual example of the request and what MyVisit does with the returned data. The `<id>` placeholder is replaced with the patient ID supplied by SMART authorization; **Abdul's name is not hardcoded**. Each search uses `_count=50`, and this prototype processes only the first returned Bundle page.

| FHIR resource | Example request | How MyVisit uses the response |
| --- | --- | --- |
| Patient | `client.patient.read()` | Shows the authorized patient's name and birth date. |
| Observation | `Observation?patient=<id>&_count=50` | Displays recorded test names, values, dates, and status without interpreting the results. |
| MedicationRequest | `MedicationRequest?patient=<id>&_count=50` | Displays prescribed medication names, available dose/frequency instructions, and prescription status. |
| Condition | `Condition?patient=<id>&_count=50` | Displays documented conditions and their clinical status, such as active or resolved. |
| Appointment | `Appointment?patient=<id>&_count=50` | Shows future dated appointments that are not cancelled or entered in error, when such records are available. |
| AllergyIntolerance | `AllergyIntolerance?patient=<id>&_count=50` | Displays documented allergy/intolerance names, clinical status, and recorded reactions, when available. |
| Immunization | `Immunization?patient=<id>&_count=50` | Displays vaccine names, occurrence dates, and completion status, when available. |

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

**What happens when information is missing or a request fails:** `Patient`, `Condition`, `MedicationRequest`, and `Observation` are essential to the current dashboard; an error retrieving one of those stops the summary from loading and displays an error instead of pretending the data is complete. `Appointment`, `AllergyIntolerance`, and `Immunization` are optional requests in this prototype. If any of those requests fails, the dashboard displays an unavailable-information message for that section. If a request succeeds but returns no matching resources, the corresponding section shows that no information is available; the wording does **not** establish that the patient has none of those records.

Cards show recorded fields without inventing missing values. Unavailable results are labelled **No information is available for this section right now**, not interpreted as the patient having no conditions or no medication. An empty list is **not** evidence that a patient has no allergies or has never been immunized. An absent medication dosage is labelled as not recorded. MedicationRequest records are prescriptions, **not** proof of patient adherence. Observation values are shown as recorded, without normal/abnormal judgement. The app displays up to 12 items per card and reads only the first result Bundle page, so it is not a complete longitudinal record. Dates are shown in the browser's local timezone when a time is present.

## Requirement 5 — Responsible development

All demonstrations must use **synthetic records from the SMART Health IT sandbox**. This is a public browser client and does not embed a client secret. Tokens are managed by the SMART JavaScript SDK during the browser session; do not put tokens, passwords, secrets, or sensitive screenshots into GitHub or the YouTube video. The checklist and questions are held in browser-page memory and not written to the FHIR server; refreshing or ending the page session can lose them. This demo has not been validated for clinical use. Authorization and FHIR endpoint availability depend on the sandbox.

## Requirement 6 — Kill the Clipboard

**Why the feature matters:** The U.S. Centers for Medicare & Medicaid Services (CMS) uses the phrase **“Kill the Clipboard”** for the goal of reducing repeated paper forms and the need for patients to re-enter health details they have already provided elsewhere. MyVisit demonstrates a patient-facing version of this idea: after the patient authorizes access to their synthetic FHIR records, the app can make an encrypted summary available through a shareable link and QR code. This may help a receiving clinician review existing information rather than asking the patient to rewrite everything from memory. It does **not** automatically fill in forms or import data into the clinician's electronic health record.

**How the patient and recipient use it:** From **Share your health summary**, the patient selects **Create sharing link + QR code**. MyVisit creates an IPS-style FHIR document, encrypts it, stores the encrypted content with an external demo service, and shows a QR code and link. The patient can share the link or let a trusted recipient scan the QR code; the recipient opens it in a SMART Health Link viewer to see the available health summary. This was demonstrated with synthetic patient Abdul Koepp in the video.

**What is shared versus printed:** The separate **Print / save my prep sheet** feature contains only the individual discussion items the patient selected and their typed questions. By contrast, the QR-code feature shares a broader summary assembled from the available FHIR resources; it is **not** filtered by the **Add to visit prep** selections and does **not** include the typed questions or Appointment resources.

**Implementation:** `ipsBundle(data)` builds a FHIR `Bundle` containing a `Composition`, the Patient resource, and retrieved Condition, MedicationRequest, Observation, AllergyIntolerance, and Immunization resources when available. `createHealthLink(data)` encrypts that document using a newly generated key and uploads the encrypted data to the external `api.vaxx.link` demo service. `drawQr()` displays the generated viewer link as a QR code. A blank allergy or immunization section must never be interpreted as confirmed absence.

**Limitations and privacy:** This is an **IPS-style FHIR document** for demonstration, not a validated, fully conformant IPS implementation. It does not include Appointment data, the visit-preparation checklist, or typed questions. If a query failed, the sharing function currently treats unavailable allergy/immunization results as empty collections, which should **not** be interpreted as confirmed absence. Link-based sharing is not production authorization. The encrypted document is hosted by an external public demo service and the shareable URL embeds decryption material, so anyone with the complete URL may read the synthetic data. Do not use real patient data. Availability of the external demo host/viewer is not guaranteed. The appointment-prep checklist and typed questions appear only in the separate printable sheet. Future improvements include explicit unavailable-section handling in the shared document, formal IPS validation, and a production-grade sharing and consent flow.

## Files

- `index.html` — dashboard, SMART redirect completion, authorized FHIR reads, prep checklist, optional sharing.
- `launch.html` — standalone launch and SMART public client settings.
- `health.html` — hosting check.
- `.nojekyll` — GitHub Pages hosting support.
- `README.md` — launch guide and recording requirement explanations.

