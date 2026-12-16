# SMART Patient App

A patient-facing SMART on FHIR app for GitHub Pages. The patient signs in against the SMART Health IT R4 sandbox. The app builds an International Patient Summary from that record and can create a SMART Health Link for it.



## Launch Instructions

**Application:** https://carmengilbert-0816.github.io/Smart-App/

**GitHub Repository:** https://github.com/carmengilbert-0816/Smart-App

**Sandbox:** SMART Health IT R4
**Launch Mode:** Standalone Patient Launch

1. Open the application link above.
2. Click Sign In.
3. Select a synthetic demonstration patient.
4. Click Login and approve access if prompted.
5. The application returns to the My Summary screen.
6. Review the patient's demographics, problems, allergies, medications, immunizations, and results.
7. Select Create health link to demonstrate the sharing feature.

The application supplies the required sandbox configuration automatically.

## Requirement 1 — Working App and Clear Purpose

The SMART Patient App allows patients to access and review their health information in one convenient location.

The application helps patients understand their available health information and reduces the need to repeatedly provide medical history.

I improved the starter application by distinguishing between information that could not be retrieved and information for which no records were returned. This improvement helps prevent misleading interpretations of missing patient information.

## Requirement 2 — FHIR Data Retrieval and Use

The application connects to the SMART Health IT R4 sandbox and retrieves information for the authorized patient.

| FHIR Resource | Example Request | Purpose |
|---|---|---|
| Patient | GET Patient/{id} | Patient demographics |
| Condition | GET Condition?patient={id}&_count=20 | Medical problems |
| AllergyIntolerance | GET AllergyIntolerance?patient={id}&_count=20 | Allergies |
| MedicationRequest | GET MedicationRequest?patient={id}&_count=20 | Medication requests |
| Immunization | GET Immunization?patient={id}&_count=20 | Immunization history |
| Observation | GET Observation?patient={id}&_count=20 | Clinical results |

The application uses client.patient.id to identify the authorized patient. The loadSummary() function retrieves the patient's information, and the search() function processes the returned FHIR resources.

The results are organized into individual sections within the patient summary.

## Requirement 3 — SMART on FHIR Workflow and Settings

### Launch Type

The application uses a standalone patient launch through launch.html.

### FHIR Server Base URL (iss)

The application uses the SMART Health IT R4 sandbox. The sandboxIss variable builds the FHIR server URL using https://launch.smarthealthit.org/v/r4/sim/ followed by encoded simulator settings and /fhir.

The SMART client library uses this address to discover the authorization and token endpoints.

### Client ID

The client ID is my_web_app. It publicly identifies the application to the sandbox authorization server. Access tokens are obtained separately during authorization.

### Requested Scopes

- launch/patient — Requests patient context.
- openid — Requests authentication identity.
- fhirUser — Requests the authenticated user's FHIR identity.
- patient/Patient.read — Retrieves patient demographics.
- patient/Condition.read — Retrieves medical problems.
- patient/AllergyIntolerance.read — Retrieves allergy information.
- patient/MedicationRequest.read — Retrieves medication requests.
- patient/Immunization.read — Retrieves immunization records.
- patient/Observation.read — Retrieves clinical observations and results.

The authorization server determines which requested permissions are granted.

### Redirect URI

https://carmengilbert-0816.github.io/Smart-App/index.html

The browser returns to this location after authorization. The redirect address must match the configuration accepted by the authorization server.

### Starting Authorization

FHIR.oauth2.authorize() in launch.html initiates authorization and directs the browser to the SMART authorization server.

### Completing Authorization

After authorization, the browser returns with an authorization code.

FHIR.oauth2.ready() in index.html handles the authorization-code exchange for an access token when needed and prepares the authorized FHIR client.

The client uses the access token to retrieve permitted patient information.

The application uses the SMART on FHIR JavaScript client library, version 3.0.1.

## Requirement 4 — Accurate and Understandable Information

Patient information is organized under clearly labeled headings.

The application distinguishes between two situations:

- None recorded — A successful search returned no matching entries.
- Could not load this information — The request failed.

An empty allergy section does not establish that the patient has no allergies.

The application displays the first page of each resource search, requesting up to 20 entries per section. Additional records may exist.

## Requirement 5 — Responsible Development

The application uses synthetic patient information from the SMART Health IT R4 sandbox.

The application requests read-only access to FHIR records.

Access tokens are obtained during authorization. Passwords, access tokens, and client secrets must be kept out of the public repository, demonstration recording, and submitted materials.

The application is intended for educational and demonstration purposes.

Current limitations include sandbox availability, incomplete patient records, granted permissions, and the number of records displayed.

## Requirement 6 — Kill the Clipboard

The application includes an International Patient Summary, a SMART Health Link, and QR code sharing functionality.

Patients can generate a health summary using information retrieved from their authorized sandbox record.

The Create health link feature encrypts the summary and generates a sharing link and QR code that a recipient can use to access the shared information.

This functionality can reduce repetitive paperwork, manual data entry, and the need for patients to remember and rewrite their health history.

Only synthetic demonstration data should be used with this sharing service.

A future improvement would allow patients to select individual sections of their health information before sharing.



 ## Files

| File | Purpose |
| --- | --- |
| `index.html` | App home and OAuth redirect target. Shows an International Patient Summary and can create a SMART Health Link. |
| `launch.html` | Patient standalone launch. Calls `FHIR.oauth2.authorize()`. |
| `health.html` | Static hosting smoke check. |
| `.nojekyll` | Serves the files as-is on GitHub Pages. |
| `README.md` | Publishing instructions and how to sign in. |

## Publish and verify

1. Put these files, including `.nojekyll`, at the root of a GitHub project repository and push them to `main`.
2. In **Settings → Pages → Build and deployment**, select **Deploy from a branch**, then **main** and **/(root)**. Save.
3. After deployment, open `launch.html` and sign in as a patient. The app opens `index.html` and shows the summary sections. **Create health link** encrypts the summary, hosts it on the public [SHL demo API](https://api.vaxx.link), and shows a QR code you can scan right away.

| Page | Default GitHub Pages URL |
| --- | --- |
| App, after sign-in | `https://<owner>.github.io/<repo>/` |
| Health check | `https://<owner>.github.io/<repo>/health.html` |
| Patient sign-in | `https://<owner>.github.io/<repo>/launch.html` |

These URLs assume a project site with the default domain. A repository named `<owner>.github.io` publishes at `https://<owner>.github.io/`, with the file paths directly under that root. [GitHub Pages setup](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## Patient sign-in

`launch.html` starts a standalone launch at the [SMART Health IT R4 sandbox](https://launch.smarthealthit.org/). The scope includes `patient/Patient.read` plus the summary resources (AllergyIntolerance, Condition, MedicationRequest, Immunization, Observation). The sandbox does not implement `Patient/$summary`, so `index.html` assembles the [International Patient Summary](https://hl7.org/fhir/uv/ips/) in the browser. **Create health link** encrypts that document and hosts it on the public [SHL demo API](https://api.vaxx.link), then builds a [SMART Health Link](https://hl7.org/fhir/uv/smart-health-cards-and-links/links-specification.html) you can scan in the [viewer](https://viewer.tcpdev.org/). [HL7 SMART App Launch](https://hl7.org/fhir/smart-app-launch/app-launch.html)
