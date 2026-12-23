# MenoMed — SMART on FHIR health summary

MenoMed is an educational, patient-facing SMART on FHIR R4 web application. It helps women in perimenopause or menopause prepare for appointments by presenting selected health records in one patient-friendly summary and allowing the patient to share an encrypted snapshot through a SMART Health Link and QR code.

**Synthetic-data demonstration only. This is not a clinical decision-support product, a complete medical record, or a production patient portal.**

## Launch instructions

The URLs below assume the repository remains `sgaripova/Smart-App`, GitHub Pages uses its default project-site address, and deployment is from the root of `main`. Verify the actual deployed URL in Settings → Pages and update these links if the repository or domain changes.

- Application: https://sgaripova.github.io/Smart-App/
- Standalone launch: https://sgaripova.github.io/Smart-App/launch.html
- Repository: https://github.com/sgaripova/Smart-App
- Health check: https://sgaripova.github.io/Smart-App/health.html
- Sandbox: https://launch.smarthealthit.org/ (SMART Health IT R4)

1. Ensure `index.html`, `launch.html`, `health.html` and the existing `.nojekyll` are in the repository root. In Settings → Pages, deploy from the `main` branch and `/(root)`.
2. Open the application URL, preferably in a fresh browser session, and click **Sign in as a patient**. Alternatively, open the standalone launch URL.
3. The app starts the SMART standalone patient launch against the R4 sandbox. Choose one of the three configured **synthetic female patients** (see Testing environment below), sign in as that patient and review the requested permissions. Accept the required read permissions to demonstrate the full app. The public sandbox client ID is `my_web_app`; no client secret is required or embedded.
4. The authorization server returns the browser to `index.html`. A successful launch displays the authorized patient's first name, last name, date of birth and recorded gender, and the Screening History, Conditions, Medications and Recent Tests/Labs cards. The sandbox may have incomplete records. Choose a synthetic patient with relevant records for the main demonstration; do not invent results when no data is available.
5. Click **Create QR Code** after the searches finish. The app encrypts the displayed summary, uploads ciphertext to the demo host, and displays the QR code and link. Click **Open recipient view**, or scan the code with a compatible device/viewer, to demonstrate what a recipient can open.
6. Use **Sign out** to clear the app's local session and return to the signed-out page. Sign-out does not revoke a previously generated shared link.

**Before submission:** Run these instructions end to end on the deployed site. The author must verify the live SMART token exchange, actual sandbox resource availability, QR creation and recipient view, and ensure repository and video links are accessible. The code has undergone local syntax and simulated SMART/FHIR/sharing tests; that does not replace a live demonstration.

## Testing environment

MenoMed uses the SMART Health IT FHIR R4 sandbox in **Patient Standalone Launch** mode. To make the demonstration relevant to the intended perimenopause and menopause use case, the default launch configuration includes three synthetic female patients selected using the SMART Launcher's demographic filters (Females, custom age range 40–65 at selection).

| Synthetic patient | Birth year | Recorded gender |
| --- | --- | --- |
| Twanda Rippin | 1973 | Female |
| Jenee Turcotte | 1979 | Female |
| Sofia Koepp | 1975 | Female |

The comma-separated synthetic patient IDs are configured in the second entry of `launchOptions` in `launch.html`. The simulator uses them to offer a patient picker; the login and consent screens remain enabled. These IDs configure the demonstration only, not the clinical retrieval logic. After sign-in, MenoMed uses the authorized patient's context (`client.patient.id`) for all patient-scoped reads. The authorization scope is unchanged. The cohort is not an application eligibility rule, and neither the age range nor recorded gender establishes a diagnosis of menopause.

To change the demo cohort, open the SMART Launcher, select Patient Standalone Launch and R4, open the Patient(s) browser, filter by the desired demographics, select multiple synthetic patients, and confirm. Update the simulator patient IDs in `launchOptions` (or use the generated FHIR base URL as the issuer). Leave login and authorization enabled.

**Additional checks before recording:** Sign in as one configured patient; confirm the four Patient Profile fields, all clinical sections and the QR code/recipient view. Sign out and select another synthetic patient; confirm the displayed identity and clinical records reflect the new authorized context rather than the previous patient. Missing gender must display "Not recorded"; a recorded `unknown` value must display "Unknown." If testing with a patient with missing clinical results, confirm that the page remains usable and shows the appropriate empty or error states.

## Requirement 1: Working app and clear purpose

MenoMed is intended for women preparing for perimenopause and menopause appointments. Their relevant clinical information can be fragmented across records or difficult to remember when filling out intake forms. The app displays a Patient Profile (first name, last name, date of birth and gender), screening-related records, documented conditions, medication records and recent laboratory/vital results in a concise dashboard.

Changes beyond the starter app include the MenoMed patient view, patient-scoped multi-resource retrieval, clearer labels for different medication record types, recent-result selection, screening record matching, explicit missing/partial-data states, and the patient-directed encrypted health summary. The app does not diagnose menopause or recommend therapies, tests, or screening schedules.

## Requirement 2: FHIR data retrieval and use

The sandbox provides synthetic R4 FHIR data. After SMART authorization, `client.patient.id` is the patient context. `client.patient.read()` reads that patient's Patient resource. For each clinical type, `searchPatient()` requests `ResourceType?patient=<authorized-patient-id>&_count=100` through the authenticated FHIR client. Clinical retrieval never uses a hardcoded patient ID or clinical result; the synthetic IDs in the simulator configuration only determine the default demonstration choices.

| FHIR resource | Key fields and purpose |
| --- | --- |
| Patient | `name[].given`, `name[].family`, `name[].text`, `birthDate`, `gender`; patient identity and recorded administrative gender. |
| Condition | `subject`, `code`, `clinicalStatus`, `verificationStatus`, onset/recorded date; documented conditions, not new diagnoses. |
| MedicationRequest | `subject`, `medicationCodeableConcept` or `medicationReference`, `status`, `authoredOn`, `dosageInstruction`; prescriptions/orders. |
| MedicationStatement | `subject`, medication, `status`, `dosage`, effective/date asserted; reported medication use. |
| MedicationDispense | `subject`, medication, `status`, handed-over/prepared date, `dosageInstruction`; dispensing records. |
| MedicationAdministration | `subject`, medication, `status`, `effectiveDateTime`/period, `dosage`; administration records. |
| Observation | `subject`, `code`, `category`, `status`, `value[x]`, `component`, `effectiveDateTime`/period, `issued`; recent laboratory/vital results and screening-related observations. |
| Procedure | `subject`, `code`, `status`, performed date/period and `outcome`; matching screening-related procedures. |
| DiagnosticReport | `subject`, `code`, `status`, effective date/period, `issued`, `conclusion`/coded conclusion; matching screening-related reports. |

The Patient Profile reads gender directly from `Patient.gender`, displays Female, Male, Other or Unknown as recorded, and displays Not recorded if it is absent or invalid. In FHIR R4 this field represents administrative gender, not necessarily biological sex or gender identity. The app does not infer gender or menopause status from names, age or other resources. No additional scope is needed because `patient/Patient.read` already grants access to this resource.

A FHIR search returns a Bundle containing entries with resources. The app checks the resources' `subject.reference` against the authorized patient's ID as an additional guard and follows appropriate pagination links (up to 20 pages per type). Search failure or incomplete pagination is shown as an explicit section notice.

The laboratory/vital view uses recorded categories and explicit LOINC codes for height (8302-2), blood pressure panel (85354-9), systolic (8480-6), diastolic (8462-4), HDL (2085-9) and LDL (13457-7). It selects the most recent retrieved resource for each test code using effective date, then issued date. A blood pressure panel reads component values; separate systolic and diastolic codes are displayed separately when there is no panel, avoiding a fabricated paired reading. Other lab/vital rows are selected by category. Values are displayed without unit conversion or invented reference ranges.

Screening history uses terminology matching on recorded Procedure, DiagnosticReport and Observation names (e.g., mammography, cervical/Pap/HPV, bone density/DXA, colorectal screening). Not every match proves that a screening was completed; the status and result are presented as recorded. It is not a screening eligibility or due-date calculator, and coded-only or differently named records may be missed. DiagnosticReport linked observation references are not followed by this implementation; a missing textual conclusion is shown as not recorded.

## Requirement 3: SMART workflow and settings

The app uses the SMART JavaScript FHIR Client v3.0.1. The code is static JavaScript in two HTML files on GitHub Pages.

| Configuration | Explanation |
| --- | --- |
| Launch type | Patient standalone launch, started outside the EHR at `launch.html`. The sandbox launcher offers the configured three-patient synthetic cohort; no EHR-provided launch ID is required for the default standalone flow. |
| FHIR issuer / base URL (`iss`) | `sandboxIss` in `launch.html` is the SMART Health IT R4 simulator URL with encoded standalone launch options, ending in `/fhir`. The SDK uses the issuer to discover SMART configuration (including authorization and token endpoints), rather than hardcoding an access token. |
| Client ID | `my_web_app` is a public application identifier accepted by this sandbox, not a password, client secret or bearer access token. |
| Redirect URI | `redirectUri: "index.html"` resolves to the deployed app's callback URL. It must match the redirect URI accepted by the authorization server. |
| Start authorization | `FHIR.oauth2.authorize({clientId, scope, redirectUri, iss})` in `launch.html` initiates authorization and redirects the browser to the sandbox's authorization endpoint. |
| Complete authorization | `FHIR.oauth2.ready()` at the end of `index.html` handles the return and uses the SDK to exchange the authorization code for an access token as needed. After success, it passes the authorized client to `loadRecord(client)`. |
| Authorized FHIR reads | `client.patient.id`, `client.patient.read()` and `client.request(...)` use the granted patient context and token. The SDK applies authorization to the FHIR requests; the app does not put tokens into URLs or console output. |

Requested scope string in `launch.html`:

```text
launch/patient openid fhirUser patient/Patient.read patient/Condition.read patient/MedicationRequest.read patient/MedicationStatement.read patient/MedicationDispense.read patient/MedicationAdministration.read patient/Observation.read patient/Procedure.read patient/DiagnosticReport.read
```

- `launch/patient`: request patient context in standalone launch.
- `openid` and `fhirUser`: request OpenID Connect identity context for the signed-in user; retained from the starter flow. The app does not use the identity response to infer the patient's clinical data.
- Each `patient/<ResourceType>.read`: requests read access to that resource type for the selected patient. These legacy SMART read scopes are kept for compatibility with the instructor's sandbox. No write, user-wide, system-wide or offline-access scope is requested.
- The authorization server determines the actual granted scopes, which may be narrower than those requested. A denied scope or unsupported resource may prevent a particular search; the app reports unavailable information and retains the remaining records.

**Walkthrough for the recording:** Show the real `authorize()` configuration (issuer, client ID, scope, redirect URI), explain the authorization redirect/consent, the return of an authorization code and the SDK's code-for-token exchange in `ready()`, then show `loadRecord()` and `searchPatient()`. Explain that code and token are different: the code is exchanged for the access token, and the token authorizes the clinical requests. Modern SMART uses PKCE for public clients; the SDK and sandbox handle the supported protocol details. Do not expose the actual code, access token, or browser storage in the submitted recording.

## Requirement 4: Accurate and understandable information

The application uses patient-facing labels, clear dates, the original units, visible clinical/status labels, and separate cards. Missing names, gender, quantities, medication instructions or results are explicitly labelled "Not recorded." Empty search results say no matching records were returned, not that a condition or screening is absent. Failed or partial searches are marked as unavailable/incomplete. Patient demographics are retained even when a clinical section cannot load.

The dashboard limits displayed entries to eight conditions, eight medication records, twelve results and six screening records; if the limit is reached, it shows the number displayed and retrieved. Medication types remain distinct and an order does not establish current use. External medication references without a usable display or contained medication are labelled with the missing name rather than guessing or requesting extra data. The app excludes entered-in-error records and refuted conditions. It preserves the status of remaining entries, including preliminary/uncertain results. It is not a complete history, a screening schedule, a diagnosis or a medical recommendation.

## Requirement 5: Responsible development

- Only synthetic patient data from the SMART sandbox should be used. The demonstration service is not appropriate for actual patient records.
- The app is a public static client: no embedded passwords, secrets, access tokens, private keys, server code or actual patient data. The only fixed patient identifiers are synthetic sandbox IDs used to configure the demonstration picker. The SMART SDK manages the local browser authorization session. The public client ID is not a secret. The app does not log tokens, paste them into the README or add them to the SMART Health Link.
- Clinical reads are restricted to the selected patient; the app makes no writes to the FHIR server. It checks the patient context, verifies returned subject references, avoids forwarding tokens to different origins for absolute pagination links, and renders FHIR text using DOM textContent.
- The browser generates a new random encryption key and uses the jose library to encrypt the selected summary before the external host receives it. The demo host's management token authorizes uploading the encrypted file and is not included in the QR. The decryption key is included in the health link intentionally; treat the entire link and QR as sensitive.
- Sign-out clears the local session but cannot revoke a previously generated link. This version does not implement automatic synchronization, enforced expiry, passcode protection, revocation, audit logging, production security/privacy review or clinical validation. The shared content is a static snapshot, not a verified/signed clinical document or formally validated IPS.
- Dependencies and the public demo host can fail or become unavailable. No actual patient data should be used even if a different SMART issuer is configured.

## Requirement 6: Kill the Clipboard feature (applies)

The **Create QR Code** button creates a patient-directed SMART Health Link. The app includes the patient's displayed demographics (name, birth date and recorded administrative gender when present) plus up to the displayed limits of selected clinical records. It prepares a FHIR R4 document Bundle (Composition, Patient and relevant resources), replaces source IDs with local UUID references, and adds section narratives identifying what was displayed and any data gaps.

The browser generates a 32-byte key and uses jose to create compact JSON Web Encryption with `alg: dir`, `enc: A256GCM` and `cty: application/fhir+json`. It then POSTs to the original `api.vaxx.link` demonstration API to allocate a link, receives an ID/management token, and uploads the ciphertext using that token. It forms a SMART Health Link payload containing the manifest URL, decryption key and label, encodes it with the viewer URL, and generates a QR code locally.

When the recipient opens the viewer, the viewer can retrieve the hosted manifest and encrypted file, decrypt and display the FHIR document without querying the original FHIR server. The same file is available from the copyable link. This can reduce repeated manual data entry at intake because the patient can bring selected recorded information rather than manually recalling all of it. It remains an educational prototype: identity verification of the recipient, secure expiry/revocation, richer and validated IPS content, and automatic refresh are future improvements.

For the recording, demonstrate creating the QR code, then opening the recipient view with synthetic data. If the public demo service is unavailable, resolve or document the issue before submission; a locally mocked QR is not evidence of a working live share.

## Reference documentation

- SMART App Launch: https://hl7.org/fhir/smart-app-launch/app-launch.html
- SMART scopes and launch context: https://hl7.org/fhir/smart-app-launch/scopes-and-launch-context.html
- SMART JS Client: https://docs.smarthealthit.org/client-js/
- FHIR R4: https://hl7.org/fhir/R4/
- SMART Health Links: https://hl7.org/fhir/uv/smart-health-cards-and-links/links-specification.html

