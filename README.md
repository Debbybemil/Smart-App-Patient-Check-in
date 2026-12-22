# SMART Patient Portal — QR-Enabled Patient Check-in

**HL7 Break the Code — Fall 2026 credential project**

A patient-facing SMART on FHIR application that retrieves existing patient information and supports digital self-check-in for scheduled appointments and walk-in visits. It uses HL7 FHIR R4 and SMART authorization to exchange information with the SMART Health IT sandbox. This is an educational interoperability prototype using synthetic patient records, not a live clinic system.

* [**Launch the working application**](https://debbybemil.github.io/Smart-App-Patient-Check-in/index.html)
* * [**Watch the HL7 Credential Video Demonstration**](https://youtu.be/1K4w9_hbT5I)
* [**Clinic QR code / scan to check in**](https://debbybemil.github.io/Smart-App-Patient-Check-in/clinic-qr.html)
* [**Source code repository**](https://github.com/Debbybemil/Smart-App-Patient-Check-in)
* [**Hosting health check**](https://debbybemil.github.io/Smart-App-Patient-Check-in/health.html)

## Launch instructions

|Setting|Value|
|-|-|
|Starting URL|https://debbybemil.github.io/Smart-App-Patient-Check-in/index.html|
|Sandbox|SMART Health IT R4 sandbox (synthetic data)|
|Launch mode|Patient standalone; sandbox launch type 3|
|Public settings to enter|None for the default launch. The public client ID, scopes, redirect and sandbox issuer are configured in `launch.html`.|

1. Open the starting URL in a browser, preferably in a fresh private window for a new patient session.
2. Click **Sign in** on the SMART Patient Portal. The application redirects to the SMART sandbox patient selection screen. Select a synthetic patient and complete the sandbox sign-in.
3. Review the SMART authorization request and approve the requested permissions for the demonstration.
4. The browser returns to `index.html`. A successful launch displays **SMART Patient Portal — My Health Record**, patient details, Patient Check-in, Recent Results, Allergies, Medical Conditions, Medications and Immunizations.
5. Review the patient's information and open **Patient Check-in**. Expand today's appointments, upcoming appointments or appointment history as appropriate.
6. Use the **Walk-in visit** option to demonstrate creating a new check-in for the synthetic patient. Select **My personal information is correct** and confirm once. A verified success screen displays the Encounter reference and status.
7. A scheduled check-in can be demonstrated only with an eligible appointment dated today that has been designated for write testing. Select the appointment, verify the information and confirm once. The application displays the Appointment reference and updated status when verified. Refresh the record to retrieve the new status. If no eligible appointment is available, demonstrate the walk-in path; do not change an unrelated appointment to make the demo work.
8. To try mobile access, open the Clinic QR Code page on another screen, scan the code using a smartphone camera and follow the patient sign-in flow. The page also offers an **Open Patient Portal** link and a printable QR code.
9. Select **Sign out** when finished. If sign-in fails, start a new session using the starting URL.

The test appointment used in the December 18, 2026 demonstration was dated that day and has already been checked in. It is not a reusable booked appointment for later dates. A new, explicitly designated synthetic test fixture is necessary to repeat the scheduled write demonstration; the temporary fixture-creation function and Appointment create permission have been removed from the submitted app.

## Requirement 1: Working app and clear purpose

**Intended users:** patients attending ambulatory primary care clinics for scheduled appointments or walk-in visits.

**Problem:** traditional patient registration often requires patients to provide demographic information that already exists electronically. Repeated verification and manual transcription can cause administrative burden, duplication and delays.

**Purpose:** support patient access to existing health information and a structured digital check-in workflow, with authorized FHIR write-back rather than a browser-only confirmation.

The patient can:

* Open the portal from a clinic QR code or directly in a browser.
* Review demographic details (name, gender, date of birth, calculated age, telephone, email, address, marital status and preferred language).
* Review recent selected measurements, allergies, medical conditions, medication orders and immunizations.
* View appointments grouped as today, upcoming, historical or without a recorded date.
* Select a scheduled appointment or walk-in visit, verify demographic information and confirm check-in.
* See a server-verified check-in reference and status.
* Indicate that personal information needs updating and receive directions to contact reception, rather than silently overwriting demographic records.

**Changes from the starter app:** the original patient standalone app displayed basic Patient demographics. This version adds the expanded health-record view, patient-friendly navigation, QR-based mobile access, appointment categorization, demographic verification, scheduled and walk-in check-in workflows, and persistent, patient-scoped FHIR creation and update operations.

## Requirement 2: FHIR data retrieval and use

The application uses the SMART Health IT FHIR R4 simulation endpoint, constructed in `launch.html` as `https://launch.smarthealthit.org/v/r4/sim/{encoded-launch-options}/fhir`.

|FHIR resource|Request|How the response is used|
|-|-|-|
|Patient|GET `Patient/{id}` via `client.patient.read()`|Patient identity and existing demographic information for verification|
|Observation|GET `Observation?patient={id}&code={LOINC-system-and-codes}`|Most recent available height, blood pressure, HDL and LDL measurements, with units and dates when supplied|
|AllergyIntolerance|GET `AllergyIntolerance?patient={id}`|Allergy description, type, category, reactions, severity, criticality and verification status|
|Condition|GET `Condition?patient={id}`|Medical conditions organized by clinical status, with recorded onset, abatement and verification details when available|
|MedicationRequest|GET `MedicationRequest?patient={id}`|Active, historical and other medication orders, ordered dates and available dosage instructions|
|Immunization|GET `Immunization?patient={id}`|Vaccines, dates and statuses|
|Appointment|GET `Appointment?patient={id}`; GET `Appointment/{id}`|Appointment date/time, description and status; select and verify a scheduled appointment|
|Appointment|PATCH `Appointment/{id}`; GET `Appointment/{id}`|Update a designated synthetic appointment to `checked-in`, then read it back to verify the new status|
|Encounter|POST `Encounter`; GET `Encounter/{id}`|Create an ambulatory walk-in Encounter with status `arrived`, then verify the saved record|
|CapabilityStatement|GET `metadata`|Confirm server support for conditional Encounter creation|

### Resource relationships and processing

The authenticated SMART session determines the patient ID. Clinical searches use `client.patient.id`, rather than an arbitrary patient ID entered by the user. FHIR references connect the resources: for example, `Condition.subject`, `Observation.subject`, `AllergyIntolerance.patient`, `MedicationRequest.subject`, `Immunization.patient`, `Appointment.participant.actor` and `Encounter.subject` identify the relevant patient.

In `index.html`:

* `loadRecord()` obtains the authorized client and reads the Patient; `showPatient()` formats demographic data.
* `loadClinicalData()` invokes `loadClinicalResource()`, which requests patient-specific resources, follows bundle pagination using the SDK, and formats the records.
* `loadResults()` requests LOINC-coded observations, follows pagination and selects the most recent matching measurements. Codes include 8302-2 (height), 85354-9 (blood pressure panel), 8480-6 and 8462-4 (systolic and diastolic), 2085-9 (HDL) and 13457-7 (LDL).
* `updateCheckinButton()` requires a visit type, appointment selection when applicable and confirmation that personal information is correct.

### Persistent check-in and bidirectional interoperability

**Walk-in:** `buildWalkinEncounter()` constructs an R4 Encounter with a check-in identifier, `status: "arrived"`, ambulatory class `AMB`, walk-in type, a reference to the authorized Patient and the administrative check-in time. `saveWalkinEncounter()` checks the server and granted scope, confirms conditional-create support, uses `client.create()` with an `If-None-Exist` identifier condition, and retrieves the saved Encounter to verify its identity and patient association. The same identifier is retained for an in-session retry.

**Scheduled:** `saveScheduledCheckin()` reads the chosen Appointment and verifies the patient association, date, eligible status, designated test identifier and resource version. It uses a version-aware JSON Patch with an `If-Match` header to change the status to `checked-in`, then reads the same Appointment back and confirms the new status.

These operations demonstrate two-way exchange: the portal retrieves data from the FHIR server and writes check-in information back to it, rather than merely displaying a local success message.

## Requirement 3: SMART workflow and settings

The application uses [SMART on FHIR JavaScript client (fhirclient.js) version 3.0.1](https://docs.smarthealthit.org/client-js/), loaded from jsDelivr.

|Mandatory component|Implementation|
|-|-|
|Launch type|Patient standalone (launch type 3), started in `launch.html`. The patient is selected during sandbox authorization; the resulting patient context identifies the record to retrieve. This is not an EHR-embedded launch.|
|FHIR server base URL (iss)|`sandboxIss` is built using the sandbox launch options and passed as `iss`. The SDK discovers SMART authorization and token endpoints using the server's SMART configuration.|
|Client ID|`my_web_app`, a public demo application identifier. It is not a client secret or an access token. This browser-based public client does not embed a client secret.|
|Scopes|The exact scope strings are defined in `launch.html` and listed below. They limit the requested access to the patient context and specified resources and actions. The authorization server may grant fewer permissions than requested.|
|Redirect URI|`index.html`, resolved to `https://debbybemil.github.io/Smart-App-Patient-Check-in/index.html`. A deployment with registered clients must use the approved redirect URI so the authorization response returns to the intended application.|
|Starting authorization|`launch.html` calls `FHIR.oauth2.authorize({ clientId, scope, redirectUri, iss })` to initiate SMART discovery and authorization and redirect the browser to the sandbox authorization server. The SDK manages state and PKCE for the public-client authorization code exchange.|
|Completing authorization|`index.html` calls `FHIR.oauth2.ready()` to handle the authorization response, exchange the authorization code for an access token when required, and return an authorized FHIR client. Subsequent patient reads, searches, Encounter creation and Appointment updates use that client and its bearer token.|
### Requested scopes

|Scope|Purpose|
|-|-|
|`launch/patient`|Requests patient context for a standalone launch|
|`openid`|Requests OpenID Connect authentication|
|`fhirUser`|Requests a FHIR reference identifying the authenticated user|
|`patient/Patient.read`|Retrieve the authorized patient's demographics|
|`patient/AllergyIntolerance.read`|Retrieve allergy records|
|`patient/Condition.read`|Retrieve medical conditions|
|`patient/MedicationRequest.read`|Retrieve medication orders|
|`patient/Immunization.read`|Retrieve immunization records|
|`patient/Observation.read`|Retrieve relevant clinical observations|
|`patient/Appointment.rus`|Read, update and search Appointment resources in the authorized patient context; used for scheduled check-in|
|`patient/Encounter.crs`|Create, read and search Encounter resources in the authorized patient context; used for walk-in check-in|

The legacy `.read` scopes cover read/search access; the granular SMART permissions use `c` (create), `r` (read), `u` (update) and `s` (search). No delete permission is requested. Write helpers verify their expected granted scopes before proceeding; denied or failed requests do not produce a verified success message.

### SMART authorization and check-in sequence

```mermaid
sequenceDiagram
    actor P as Patient
    participant L as launch.html
    participant A as SMART authorization server
    participant I as index.html
    participant F as FHIR R4 server
    P->>L: Open portal directly or scan clinic QR
    L->>A: Discover endpoints and authorize (patient standalone)
    A-->>P: Select synthetic patient and approve permissions
    A-->>I: Redirect with authorization code and state
    I->>A: Exchange authorization code via SDK
    A-->>I: Access token and patient context
    I->>F: Authorized Patient read and clinical searches
    F-->>I: Patient and related FHIR resources
    I-->>P: Display health record and appointments
    P->>I: Review details and confirm check-in
    alt Eligible scheduled test appointment
        I->>F: Read Appointment and PATCH status
        I->>F: Read same Appointment
        F-->>I: Verified checked-in status
    else Walk-in
        I->>F: Check capability and conditionally create Encounter
        I->>F: Read created Encounter
        F-->>I: Saved Encounter reference
    end
    I-->>P: Display verified result or an error
```

## Requirement 4: Accurate and understandable information

* The interface uses labelled sections, readable tables and cards, text status labels, consistent navigation and appointment grouping.
* Missing demographic or measurement values are generally displayed as **Not recorded**. A missing dosage instruction, date or other optional value may be omitted rather than invented.
* An empty clinical search displays a message that no matching records were found. This does not establish that a patient has no allergies, conditions or medications.
* Loading messages and retrieval errors distinguish unavailable information from successfully retrieved data. Check-in errors are displayed instead of claiming an unverified write has succeeded.
* Conditions and medication orders are grouped by recorded status; an active order is not proof that the patient is taking the medication. The results section shows only the specified observations, not every clinical result.
* Appointment dates and displayed check-in times use the browser's local time. Appointments without a usable date are listed separately.
* If demographic corrections are needed, the patient is directed to reception; the portal does not claim that demographic information has been corrected.

The portal presents the data returned by the simulator and does not independently validate clinical accuracy or provide medical advice.

## Requirement 5: Responsible development

* **Synthetic data only:** the default deployment uses the SMART Health IT R4 sandbox. Do not use it with real patient information. Write operations explicitly restrict the server to the SMART simulation host and path.
* **Authentication and access protection:** SMART authorization and patient-scoped requests are handled by the JavaScript SDK. Public settings are included in the source; passwords, access tokens and client secrets are not hard-coded. The SDK manages the browser session, and Sign out clears browser session storage. The application logs granted scope strings, not token values. Demo materials must not expose credentials or tokens.
* **Controlled writes:** scheduled updates require a same-day, booked or arrived Appointment for the authorized patient and a designated synthetic test identifier; the update uses a resource version and verifies the result. Conditional Encounter creation helps prevent duplicates during retry of the same submission. No deletion or direct Patient demographic update is implemented.
* **Limitations:** the appointment selector may display eligible-by-date/status records that are not marked for write testing; the write helper rejects those records. The appointment list may still show the prior status until refreshed. A fresh browser session can create a new walk-in check-in, so the retry protection is not a comprehensive cross-session duplicate prevention system.
* **Timing and workflow limitations:** a walk-in Encounter's start is the administrative check-in timestamp, not an independently measured physical arrival time. Scheduled check-in persists the Appointment status, not a separate check-in timestamp. A demographic confirmation is not a separately persisted record. No receptionist queue, demographic correction transmission, production EMR connection or measured efficiency outcome is implemented.

This project demonstrates technical interoperability in a test environment. Production deployment would require organizational approval, identity and access governance, security and privacy assessment, workflow integration and validation.

## Requirement 6: Not applicable

The application is patient-facing and has a **QR-enabled digital intake workflow** aligned with the goal of reducing repetitive administrative data entry. However, its clinic QR code contains an application launch URL, not an International Patient Summary, SMART Health Link or shareable patient record. It does not implement a patient-to-provider health-record sharing feature for the optional credential requirement.

The workflow allows the patient to scan the clinic QR code, authenticate, retrieve existing demographic and clinical information, review the details and record check-in through FHIR. This supports verification rather than re-entering information already available in the health record. A future patient-controlled health-information-sharing feature could extend this approach. No reduction in actual patient waiting time or re-entry burden has been measured.

## Demonstration and verification

The following synthetic-data tests were performed on December 18, 2026:

|Test|Observed result|
|-|-|
|Patient standalone sign-in|Authorized patient record displayed|
|QR-enabled access|Portal opened on a smartphone|
|Walk-in check-in|Encounter 5140652 created, displayed as `arrived` and verified against the FHIR server|
|Scheduled check-in|Designated Appointment 5140732 changed from `booked` to `checked-in` and verified against the server|
|Scheduled persistence|Refreshing the portal retrieved the updated `checked-in` status|

These are historical test results from the synthetic sandbox, not permanent fixtures guaranteed to remain available to reviewers. The current launch can be tested independently with a synthetic patient.

## Repository files

|File|Purpose|
|-|-|
|[launch.html](launch.html)|Standalone SMART launch, issuer, client identifier, scopes and redirect configuration|
|[index.html](index.html)|Authorized health record display, appointment selection, check-in and FHIR write-back|
|[clinic-qr.html](clinic-qr.html)|QR-enabled clinic check-in entry point and printable instructions|
|[Clinic-Check-in-QR.png](Clinic-Check-in-QR.png)|Static clinic QR image|
|[health.html](health.html)|Static hosting smoke check|
|`.nojekyll`|Serve static files directly through GitHub Pages|
|README.md|Reviewer launch instructions and supporting credential explanations|

## Publishing a copy

Keep the repository files at the root. In GitHub **Settings → Pages**, deploy from the `main` branch and `/(root)` folder. If a new fork changes the hosting URL, regenerate the clinic QR image for that deployment and review the redirect and test-identifier configuration before using the write features.

## References

* [HL7 Break the Code — Fall 2026 Credential Requirements](https://confluence.hl7.org/spaces/HBC2C/pages/513541787/Week+12-13+Fall+2026+Credential+Requirements)
* [HL7 FHIR R4](https://hl7.org/fhir/R4/)
* [SMART App Launch](https://hl7.org/fhir/smart-app-launch/)
* [SMART Health IT JavaScript client](https://docs.smarthealthit.org/client-js/)
* [SMART Health IT Launcher](https://launch.smarthealthit.org/)
* [CMS Kill the Clipboard](https://www.cms.gov/health-tech-ecosystem/early-adopters/kill-the-clipboard)

