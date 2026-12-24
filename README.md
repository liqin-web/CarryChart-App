# Carry Chart App - a Smart patient app

A medical summary for travelers. A patient signs in, sees the key facts from their health record on one page, and can share them with a doctor by QR code.

Built for HL7 Break the Code, Fall 2026.

| | |
| --- | --- |
| **Live app (start here)** | https://liqin-web.github.io/CarryChart-App/ |
| **Source code** | https://github.com/liqin-web/CarryChart-App |
| **Starter app** | https://github.com/samoanGuy7/Smart-App |
| **Data** | Made-up patients from the SMART Health IT R4 sandbox |

This is a demo, not a medical device. Do not use it with real medical records.

## Launch instructions

| Setting | Value |
| --- | --- |
| First URL to open | https://liqin-web.github.io/CarryChart-App/ |
| Sandbox | [SMART Health IT](https://launch.smarthealthit.org/), FHIR R4. The app opens it for you. |
| Launch mode | Patient standalone launch |
| Settings to enter | None. The client ID, scopes and sandbox address are already in `launch.html`. |

1. Open the first URL in a current browser. You see the Carry Chart cover page.
2. Select **Sign in**. The app sends you to the SMART sandbox.
3. On **Patient Login**, choose a patient from the list. The password is already filled in, and the sandbox accepts any password. Select **Login**.
4. On **Authorize App Launch**, select **Approve**.
5. The sandbox returns you to Carry Chart, and the summary loads.

**A successful launch shows** the patient's name, birth date, age and gender, then these sections: Share with a doctor, Allergies, Health conditions, Current prescriptions, Vaccinations, and Other results. A section with no data says so. Sandbox patients differ, so try another patient if one has few records.

**To test sharing**

1. Under **Share with a doctor**, select **Create QR code**.
2. Scan the code with a second device, or select **Open the shared summary**.
3. Select **Show passcode** in Carry Chart, and type the 6 digits into the viewer.
4. The viewer shows the same summary. Select **Stop sharing** in Carry Chart to end access.

**If something goes wrong:** use a private browser window, or select **Sign out** and sign in again.

## Requirement 1: Working app and clear purpose

**Purpose.** When people need medical care away from home, the treating doctor often cannot see their health record. The patient has to rely on memory, which is slow and prone to error, especially during illness. Carry Chart retrieves key information from the patient's existing FHIR record, organizes it on one page, and lets the patient share it with the doctor through a passcode-protected QR code.

**Intended user.** A patient who needs care away from home. The reader of the summary is a doctor who has never met them.

**Main changes from the starter app**

1. **The patient's name is a clear heading.** The starter showed the name, gender, birth date and age together on one line. Now the name is the heading, with the birth date below it, so the doctor can match the record to the right person instead of relying only on what someone says.
2. **The medical history is organized.** The main list shows long-term conditions and illnesses from the last 6 months. Older short-term illnesses, and social details recorded as findings, are folded under "Other records", so the important information stands out.
3. **Sharing by QR code is safer.** In the starter, anyone who scanned the code could open the summary, and the code had no time limit. Now it needs a 6-digit passcode, expires after 1 hour, and can be stopped at any time.

Other additions: a cover page, allergies in a red-bordered box with reactions and risk, dosage and dates for prescriptions, vaccination dates, the newest height, blood pressure, HDL and LDL with units, a print view, and clear messages when something is missing.

## Requirement 2: FHIR data retrieval and use

All requests are FHIR R4 reads for the signed-in patient. The patient ID comes from the SMART launch and is never typed into the code.

| Resource | Request | How the app uses it |
| --- | --- | --- |
| Patient | `Patient/{id}` | Name, birth date, age, gender |
| AllergyIntolerance | `?patient={id}` | Name, reaction, risk. Resolved, refuted and mistaken entries are left out. |
| Condition | `?patient={id}` | Name, start date, remission. Resolved, refuted and mistaken entries are left out. |
| MedicationRequest | `?patient={id}&status=active` | Medicine, dosage, date prescribed |
| Immunization | `?patient={id}` | Completed vaccines, grouped by name |
| Observation | `?patient={id}&code=...` | Newest result for each LOINC code below |

| Observation | LOINC code |
| --- | --- |
| Height | `8302-2` |
| Blood pressure | `85354-9`, with systolic `8480-6` and diastolic `8462-4` |
| HDL | `2085-9` |
| LDL | `13457-7` |
| Blood type, only if recorded | `882-1`, or `883-9` with `10331-7` |

**Relationships**

- Every clinical resource points to the Patient through its `patient` or `subject` field. Searching with the patient ID follows that link.
- One blood pressure Observation holds systolic and diastolic as two `component` values. If a server sends them separately, the app pairs them only when their times match.
- A MedicationRequest may name its medicine directly, or in a Medication record inside it. The app reads both.

**From request to page**

1. `client.patient.read()` reads the Patient.
2. `Promise.all()` starts the other five searches at the same time.
3. The `search()` function sends each request with `client.request()`. It adds the patient ID from the authorization and follows every "next" page, so newer records are not missed.
4. The server returns a Bundle. The app filters it by status fields, sorts it by date, and shows it in the matching section.

## Requirement 3: SMART workflow and settings

**Library:** [fhirclient.js 3.0.1](https://github.com/smart-on-fhir/client-js), loaded from jsDelivr.

1. **Start.** **Sign in** in `index.html` links to `launch.html`.
2. **Ask for authorization.** `launch.html` builds the FHIR server address (`iss`) and calls `FHIR.oauth2.authorize()` with the client ID, scopes and redirect URI. The library reads the server's SMART configuration to find the login and token addresses, then sends the browser there.
3. **Log in and agree.** The patient logs in to the sandbox and approves the permissions.
4. **Return with a code.** The sandbox sends the browser back to `index.html` with a one-time code.
5. **Get the token.** `FHIR.oauth2.ready()` exchanges the code for an access token and learns which patient was chosen.
6. **Read data.** The library adds the token to every FHIR request.

```mermaid
sequenceDiagram
    participant P as Patient
    participant A as Carry Chart
    participant S as SMART sandbox
    P->>A: Select Sign in (launch.html)
    A->>S: FHIR.oauth2.authorize()
    P->>S: Choose a patient, Login, Approve
    S-->>A: Return to index.html with a one-time code
    A->>S: FHIR.oauth2.ready() exchanges the code
    S-->>A: Access token and patient ID
    A->>S: Read Patient, then five more resources
    S-->>A: FHIR data
    A-->>P: Summary
```

| Setting | Value |
| --- | --- |
| Launch type | Patient standalone, authorization code with PKCE |
| Client ID | `my_web_app` (public client, no secret) |
| Redirect | `index.html` |
| FHIR server | `https://launch.smarthealthit.org/v/r4/sim/.../fhir`, built in `launch.html` |

| Scope | Why |
| --- | --- |
| `launch/patient` | Lets the sandbox tell the app which patient was chosen |
| `openid fhirUser` | Identifies the signed-in user. Kept from the starter, not shown on the page. |
| `patient/Patient.read` | Name, birth date, gender |
| `patient/AllergyIntolerance.read` | Allergies |
| `patient/Condition.read` | Health conditions |
| `patient/MedicationRequest.read` | Prescriptions |
| `patient/Immunization.read` | Vaccinations |
| `patient/Observation.read` | Results |

The sandbox accepts any public client ID. For a real health system, the app would first be registered with the organization that runs the authorization server. That step issues the client ID and records the exact redirect URI.

## Requirement 4: Accurate and understandable information

**Source of information.** Patients cannot add or edit details in the app. Everything shown comes from the existing health record.

**Presentation**

- Plain labels, with numbers and units together, and dates where the record has one.
- Allergies stand out in a red-bordered box. Warnings use words as well as color.
- The page tells doctors how conditions are sorted.

**Allergies.** The app always reminds the doctor to ask the patient, because a new allergy may not be in the FHIR record yet.

**Prescriptions.** The app shows all active prescriptions. Some may be medicines the patient no longer takes, because the record often has no accurate stop date. I chose to keep more medicines on the list, so the doctor can use it as a checklist with the patient.

**Missing data.** The app separates "nothing recorded" from "did not load".

| Situation | What the app does |
| --- | --- |
| A result is not in the record | Shows "Not recorded" |
| No allergies in the record | Says this does not mean there are none, and to ask the patient |
| A section fails to load | Says so in that section. The patient can still share, and the doctor sees "INCOMPLETE" with the names of the missing sections. |
| No patient name in the record | Turns off sharing, because the doctor could not check whose summary it is |

**Data limitations**

- A refill usually does not update the original prescription, and a stopped medicine may still be listed as active.
- FHIR records often do not say whether an illness is short-term. The app uses a list of illness names, so some may be sorted wrongly. They stay in the main list or under "Other records", never hidden.
- Only one LDL code is requested. A result stored under another code, such as `18262-6`, shows as "Not recorded".
- The summary has not been checked by a clinician, and the page says so.

## Requirement 5: Responsible development

- **Synthetic data only.** The app connects only to the SMART sandbox, which holds made-up patients.
- **No secrets in the code.** This is a public client with no client secret. The repository has no passwords or access tokens.
- **Tokens stay in the browser.** The FHIR library keeps the access token in this tab's session storage. Signing out clears it.
- **Read-only.** The app never writes to the FHIR server.
- **Least data shared.** A shared summary leaves out address, phone and ID numbers.
- **AI assistance.** The code was written with an AI coding assistant. I made the clinical decisions and tested the live app.

**Limitations**

- It works with the SMART sandbox only and has not been tested with a real health system.
- Sharing uses a public test server that is not suitable for real records.
- The shared document follows the layout of an International Patient Summary (IPS) but has not been checked with the HL7 FHIR Validator.
- It needs an internet connection. A printed copy works without one.
- The app is in English only.

## Requirement 6: "Kill the Clipboard" feature

**What it shares.** Name, gender, birth date, allergies, health conditions, active prescriptions, vaccinations and the results listed above. It does not share the address, phone number or ID numbers.

**How it works**

| Step | What happens |
| --- | --- |
| 1. Retrieve | The app uses the FHIR resources it read after sign-in. |
| 2. Assemble | It puts them into an IPS-style FHIR document Bundle. |
| 3. Encrypt | It locks the Bundle in the browser with a new random key. |
| 4. Upload | It sends the locked file to a public test server, `api.vaxx.link`, with a passcode and a 1-hour limit. The server never receives the key. |
| 5. Share | It makes a [SMART Health Link](https://hl7.org/fhir/uv/smart-health-cards-and-links/links-specification.html) and a QR code, which hold the file's address and the key, but not the record itself. |

The doctor scans the code, types the passcode, and reads the summary in the [Commons Project viewer](https://viewer.tcpdev.org/).

**What the recipient can open.** A web page with the same sections the patient sees. They can switch to structured tables, or save the summary as a PDF or as FHIR data.

**How it reduces repeated entry.** The patient does not have to recall their medical background or write it on a form again. The information comes from the existing record.

**Why the passcode is on the phone.** A patient who is ill or under stress may not be able to remember one. The app shows it on the patient's own screen, so there is nothing to memorize.

**Privacy**

- Each code has a new passcode, so a photo of the QR code alone does not open the summary.
- A code stops working after 1 hour, or sooner if the patient selects **Stop sharing**, makes a new code or signs out.
- A recipient who has opened the summary can keep a copy. The app cannot take it back, or prove that the recipient is a clinician.

**What works now.** Creating the encrypted link and QR code, the passcode, the time limit, stopping early, and opening the summary in the viewer.

**When the patient cannot use the phone.** The QR code needs a patient who is awake and can unlock the phone. For emergencies, the app suggests carrying a printed copy with the passport.

**Planned improvements**

- A secure server for real records
- Checking the shared document with the HL7 FHIR Validator
- Confirming that the person who scans is a clinician
- Importing the summary directly into a clinic's record system
- More languages, because the users are travelers

The other QR code, on the cover page, only opens the sign-in page. It shares no health data.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Cover page, summary and sharing. Also the page the sandbox returns to. |
| `launch.html` | Starts sign-in |
| `health.html` | Checks that the site is online |
| `launch/`, `prompts/` | From the starter app. Not used by Carry Chart. |

The site is plain HTML, CSS and JavaScript on GitHub Pages, with no build step. It also loads [qrcodejs](https://github.com/davidshimjs/qrcodejs) for QR codes and [jose](https://github.com/panva/jose) for encryption.
