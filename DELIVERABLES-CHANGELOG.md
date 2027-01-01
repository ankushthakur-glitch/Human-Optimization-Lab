# Design Deliverables Change Log

What changed in the HOL design deliverables, day by day.

How to write an entry (the 8 PM job writes one automatically each weekday):

- One `## DD-Mon-YYYY` section per day, newest last.
- `- Added: Portal / Feature / Sub feature` when a page is delivered.
- `- Removed: Portal / Feature / Sub feature` when a page is dropped.
- Any other `- ` line is a note on the day's work.

Portal is one of: Global Pages, Super Admin Portal, Provider Portal, Patient Portal.

## 22-Sep-2026

- Component library baseline
- Human Optimization brand: favicon, logo and storage keys
- Added: Global Pages / Design System / Design system

## 23-Sep-2026

- EHR patients screen, brand refresh, logo and colour review pages
- First visit lands on the light theme
- Adopted the Variation 5 logo and teal as the default accent
- Added: Provider Portal / Patients / Patient worklist
- Added: Provider Portal / Patients / Register patient

## 24-Sep-2026

- Built the login flow: sign in, two-factor setup and verification, password reset, account activation
- Designed the invitation email for desktop and mobile
- Built the error states: page not found, permission denied, offline, session expired
- Added the session timeout warning and the logo loader
- Built the Super Admin Practices module: practice list and practice details
- Practice setup now captures group NPI and a primary contact; addresses dropped from the form
- Set up the Design Deliverables sheet
- Auth, error states, Super Admin practices and design deliverables register
- Capture legal name, NPI, primary contact, programs and plan limits on practice setup
- Serve the invite and first sign-in to clinic managers as well as the Super Admin
- Drop legal name, addresses, programs and plan limits from practice setup
- Drop title from the practice primary contact
- Drop the default location option from practice setup
- Remove practice delete; deactivate is the only way to take a practice offline
- React Native patient app with invite, activation and set password
- Ship the app's fonts so the /app web build renders
- Match the portal's design system and show the app in a phone frame on wide screens
- Cyan DME Clinical EHR demo gallery at /dme
- Layout options and primary colour customization in the DME demo gallery
- Use the gallery's theme customizer in the DME demo, add plum
- Rebrand demo as Lakeside Sleep Center, deepen plum
- Clinic manager and provider portals, onboarding flows, bulk import
- Rebuild patient app web bundle
- Refine patient records, locations and users; mobile UI polish
- Patient duplicate review, record refinements; rebuild mobile bundle
- Added: Global Pages / Authentication / Sign in
- Added: Global Pages / Authentication / Two-factor verification
- Added: Global Pages / Authentication / Two-factor setup
- Added: Global Pages / Authentication / Forgot password
- Added: Global Pages / Authentication / Reset code sent
- Added: Global Pages / Authentication / Reset password
- Added: Global Pages / Authentication / Set password
- Added: Global Pages / Authentication / Activate account
- Added: Global Pages / Authentication / Invitation email (desktop)
- Added: Global Pages / Authentication / Invitation email (mobile)
- Added: Global Pages / Session / Session expired
- Added: Global Pages / Error States / All error states
- Added: Global Pages / Error States / Permission denied
- Added: Global Pages / Error States / No internet connection
- Added: Global Pages / Error States / Page not found
- Added: Super Admin Portal / Practices / Practice list
- Added: Super Admin Portal / Practices / Practice details
- Added: Global Pages / Dme / Foundations
- Added: Global Pages / Dme / Icons
- Added: Global Pages / Dme / Layouts
- Added: Global Pages / Dme / Dme
- Added: Global Pages / Dme Screens / Side Nav
- Added: Global Pages / Dme Screens / Top Nav
- Added: Provider Portal / Clinic Manager Portal / Edit location
- Added: Provider Portal / Clinic Manager Portal / Location details
- Added: Provider Portal / Clinic Manager Portal / Add location
- Added: Provider Portal / Clinic Manager Portal / Locations (list)
- Added: Provider Portal / Clinic Manager Portal / Edit patient
- Added: Provider Portal / Clinic Manager Portal / Patient profile
- Added: Provider Portal / Clinic Manager Portal / Review possible duplicate
- Added: Provider Portal / Clinic Manager Portal / Possible duplicates queue
- Added: Provider Portal / Clinic Manager Portal / Patient onboarding form
- Added: Provider Portal / Clinic Manager Portal / Patients (list, bulk import)
- Added: Provider Portal / Clinic Manager Portal / Users: providers tab (list, bulk import)
- Added: Provider Portal / Clinic Manager Portal / Edit provider
- Added: Provider Portal / Clinic Manager Portal / Provider profile
- Added: Provider Portal / Clinic Manager Portal / Add provider
- Added: Provider Portal / Provider Portal / Edit patient
- Added: Provider Portal / Provider Portal / Patient profile
- Added: Provider Portal / Provider Portal / Add patient and send invite
- Added: Provider Portal / Provider Portal / Patients (list, bulk import, send invites)
- Added: Provider Portal / Clinic Manager Onboarding / Invitation email (desktop)
- Added: Provider Portal / Clinic Manager Onboarding / Invitation email (mobile)
- Added: Provider Portal / Clinic Manager Onboarding / Activate account
- Added: Provider Portal / Clinic Manager Onboarding / Set password
- Added: Provider Portal / Clinic Manager Onboarding / Two-factor setup
- Added: Provider Portal / Clinic Manager Portal / Users: non-clinical users tab (list, add, view, edit panels)
- Added: Provider Portal / Provider Onboarding / Invitation email (desktop)
- Added: Provider Portal / Provider Onboarding / Invitation email (mobile)
- Added: Provider Portal / Provider Onboarding / Activate account
- Added: Provider Portal / Provider Onboarding / Set password
- Added: Provider Portal / Provider Onboarding / Two-factor setup
- Added: Patient Portal / Patient Onboarding / Invitation email (desktop)
- Added: Patient Portal / Patient Onboarding / Invitation email (mobile)
- Added: Patient Portal / Patient Onboarding / Activate account (mobile app)
- Added: Patient Portal / Patient Onboarding / Sign in (mobile app)

## 25-Sep-2026

- Practice and provider adoption views, table pager; practice directory refinements
- Onboarding prototype, mobile error states, health record view
- Added: Patient Portal / Patient Onboarding / Consent
- Added: Patient Portal / Patient Onboarding / Daily habits
- Added: Patient Portal / Patient Onboarding / Medications
- Added: Patient Portal / Error States (mobile app) / All error states
- Added: Patient Portal / Error States (mobile app) / Page not found
- Added: Patient Portal / Error States (mobile app) / Session expired
- Added: Patient Portal / Error States (mobile app) / No internet connection
- Added: Patient Portal / Error States (mobile app) / Something went wrong

## 28-Sep-2026

- HOL illustration set, admin dashboard and settings, illustration handoff; drop patient app v2
- Meaningful motion for every spot illustration; remove DME demo
- Play gallery illustrations only on hover
- Patient chart, list sync status, patient app onboarding
- Make /screens/patients the only provider portal
- Resolve possible duplicates without clinic manager review
- Patient app tabs: home, results, plan, care team, assistant
- Chart dashboard overview from the biomarkers tracker
- Animate vitals trend range switch; return to portal after session expiry
- Added: Super Admin Portal / Dashboard / Dashboard (coming soon)
- Added: Super Admin Portal / Practices / Provider adoption
- Added: Super Admin Portal / Settings / Settings (coming soon)
- Added: Global Pages / Error States (web) / No internet connection
- Added: Global Pages / Error States (web) / All error states
- Added: Global Pages / Error States (web) / Permission denied
- Added: Global Pages / Illustrations / Handoff: usage and downloads
- Added: Super Admin Portal / Login and Authentication / Activate account
- Added: Super Admin Portal / Login and Authentication / Forgot password
- Added: Super Admin Portal / Login and Authentication / Invitation email (mobile)
- Added: Super Admin Portal / Login and Authentication / Invitation email (desktop)
- Added: Super Admin Portal / Login and Authentication / Sign in
- Added: Super Admin Portal / Login and Authentication / Reset code sent
- Added: Super Admin Portal / Login and Authentication / Reset password
- Added: Super Admin Portal / Login and Authentication / Set password
- Added: Super Admin Portal / Login and Authentication / Two-factor setup
- Added: Super Admin Portal / Login and Authentication / Two-factor verification
- Added: Provider Portal / Patients / Edit patient
- Added: Provider Portal / Patient Chart / Dashboard: face sheet
- Added: Provider Portal / Patients / Add patient and send invite
- Added: Provider Portal / Patients / Patients (list, health record sync status, bulk import, send invites)
- Added: Clinic Manager Portal / Locations / Edit location
- Added: Clinic Manager Portal / Locations / Location details
- Added: Clinic Manager Portal / Locations / Add location
- Added: Clinic Manager Portal / Locations / Locations (list)
- Added: Clinic Manager Portal / Patients / Edit patient
- Added: Clinic Manager Portal / Patients / Patient profile
- Added: Clinic Manager Portal / Patients / Review possible duplicate
- Added: Clinic Manager Portal / Patients / Possible duplicates queue
- Added: Clinic Manager Portal / Patients / Patient onboarding form
- Added: Clinic Manager Portal / Patients / Patients (list, bulk import)
- Added: Clinic Manager Portal / Users / Users: providers tab (list, bulk import)
- Added: Clinic Manager Portal / Users / Edit provider
- Added: Clinic Manager Portal / Users / Provider profile
- Added: Clinic Manager Portal / Users / Add provider
- Added: Global Pages / Error States (web) / Session expired
- Added: Global Pages / Design System / Illustration library
- Added: Global Pages / Error States (web) / Page not found
- Added: Global Pages / Error States (mobile app) / All error states
- Added: Global Pages / Error States (mobile app) / Page not found
- Added: Global Pages / Error States (mobile app) / Session expired
- Added: Global Pages / Error States (mobile app) / No internet connection
- Added: Global Pages / Error States (mobile app) / Something went wrong
- Added: Provider Portal / Patient Chart / Dashboard: timeline
- Added: Provider Portal / Patient Chart / Encounters
- Added: Provider Portal / Patient Chart / Diagnoses
- Added: Provider Portal / Patient Chart / Medications: active
- Added: Provider Portal / Patient Chart / Medications: past
- Added: Provider Portal / Patient Chart / Allergies
- Added: Provider Portal / Patient Chart / Vitals: card view
- Added: Provider Portal / Patient Chart / Vitals: table view
- Added: Provider Portal / Patient Chart / Lab results: reports
- Added: Provider Portal / Patient Chart / Lab results: biomarker trends
- Added: Provider Portal / Patient Chart / Imaging reports
- Added: Provider Portal / Patient Chart / Vaccines
- Added: Provider Portal / Patient Chart / Documents
- Added: Provider Portal / Patient Chart / Profile
- Added: Provider Portal / Patient Chart / Before consent
- Added: Provider Portal / Patient Chart / Record building (sync now)
- Added: Provider Portal / Patient Chart / Sync failed (retry sync)
- Added: Clinic Manager Portal / Login and Authentication / Invitation email (desktop)
- Added: Clinic Manager Portal / Login and Authentication / Invitation email (mobile)
- Added: Clinic Manager Portal / Login and Authentication / Activate account
- Added: Clinic Manager Portal / Login and Authentication / Set password
- Added: Clinic Manager Portal / Login and Authentication / Two-factor setup
- Added: Clinic Manager Portal / Login and Authentication / Sign in
- Added: Clinic Manager Portal / Login and Authentication / Two-factor verification
- Added: Clinic Manager Portal / Login and Authentication / Forgot password
- Added: Clinic Manager Portal / Login and Authentication / Reset code sent
- Added: Clinic Manager Portal / Login and Authentication / Reset password
- Added: Clinic Manager Portal / Users / Users: non-clinical users tab (list, add, view, edit panels)
- Added: Provider Portal / Login and Authentication / Invitation email (desktop)
- Added: Provider Portal / Login and Authentication / Invitation email (mobile)
- Added: Provider Portal / Login and Authentication / Activate account
- Added: Provider Portal / Login and Authentication / Set password
- Added: Provider Portal / Login and Authentication / Two-factor setup
- Added: Provider Portal / Login and Authentication / Sign in
- Added: Provider Portal / Login and Authentication / Two-factor verification
- Added: Provider Portal / Login and Authentication / Forgot password
- Added: Provider Portal / Login and Authentication / Reset code sent
- Added: Provider Portal / Login and Authentication / Reset password
- Added: Patient Portal / Login and Authentication / Invitation email (desktop)
- Added: Patient Portal / Login and Authentication / Invitation email (mobile)
- Added: Patient Portal / Login and Authentication / Activate account (mobile app)
- Added: Patient Portal / Login and Authentication / Sign in (mobile app)
- Removed: Provider Portal / Patients / Patient worklist
- Removed: Provider Portal / Patients / Register patient
- Removed: Global Pages / Authentication / Sign in
- Removed: Global Pages / Authentication / Two-factor verification
- Removed: Global Pages / Authentication / Two-factor setup
- Removed: Global Pages / Authentication / Forgot password
- Removed: Global Pages / Authentication / Reset code sent
- Removed: Global Pages / Authentication / Reset password
- Removed: Global Pages / Authentication / Set password
- Removed: Global Pages / Authentication / Activate account
- Removed: Global Pages / Authentication / Invitation email (desktop)
- Removed: Global Pages / Authentication / Invitation email (mobile)
- Removed: Global Pages / Session / Session expired
- Removed: Global Pages / Error States / All error states
- Removed: Global Pages / Error States / Permission denied
- Removed: Global Pages / Error States / No internet connection
- Removed: Global Pages / Error States / Page not found
- Removed: Global Pages / Dme / Foundations
- Removed: Global Pages / Dme / Icons
- Removed: Global Pages / Dme / Layouts
- Removed: Global Pages / Dme / Dme
- Removed: Global Pages / Dme Screens / Side Nav
- Removed: Global Pages / Dme Screens / Top Nav
- Removed: Provider Portal / Clinic Manager Portal / Edit location
- Removed: Provider Portal / Clinic Manager Portal / Location details
- Removed: Provider Portal / Clinic Manager Portal / Add location
- Removed: Provider Portal / Clinic Manager Portal / Locations (list)
- Removed: Provider Portal / Clinic Manager Portal / Edit patient
- Removed: Provider Portal / Clinic Manager Portal / Patient profile
- Removed: Provider Portal / Clinic Manager Portal / Review possible duplicate
- Removed: Provider Portal / Clinic Manager Portal / Possible duplicates queue
- Removed: Provider Portal / Clinic Manager Portal / Patient onboarding form
- Removed: Provider Portal / Clinic Manager Portal / Patients (list, bulk import)
- Removed: Provider Portal / Clinic Manager Portal / Users: providers tab (list, bulk import)
- Removed: Provider Portal / Clinic Manager Portal / Edit provider
- Removed: Provider Portal / Clinic Manager Portal / Provider profile
- Removed: Provider Portal / Clinic Manager Portal / Add provider
- Removed: Provider Portal / Provider Portal / Edit patient
- Removed: Provider Portal / Provider Portal / Patient profile
- Removed: Provider Portal / Provider Portal / Add patient and send invite
- Removed: Provider Portal / Provider Portal / Patients (list, bulk import, send invites)
- Removed: Provider Portal / Clinic Manager Onboarding / Invitation email (desktop)
- Removed: Provider Portal / Clinic Manager Onboarding / Invitation email (mobile)
- Removed: Provider Portal / Clinic Manager Onboarding / Activate account
- Removed: Provider Portal / Clinic Manager Onboarding / Set password
- Removed: Provider Portal / Clinic Manager Onboarding / Two-factor setup
- Removed: Provider Portal / Clinic Manager Portal / Users: non-clinical users tab (list, add, view, edit panels)
- Removed: Provider Portal / Provider Onboarding / Invitation email (desktop)
- Removed: Provider Portal / Provider Onboarding / Invitation email (mobile)
- Removed: Provider Portal / Provider Onboarding / Activate account
- Removed: Provider Portal / Provider Onboarding / Set password
- Removed: Provider Portal / Provider Onboarding / Two-factor setup
- Removed: Patient Portal / Patient Onboarding / Invitation email (desktop)
- Removed: Patient Portal / Patient Onboarding / Invitation email (mobile)
- Removed: Patient Portal / Patient Onboarding / Activate account (mobile app)
- Removed: Patient Portal / Patient Onboarding / Sign in (mobile app)
- Removed: Patient Portal / Error States (mobile app) / All error states
- Removed: Patient Portal / Error States (mobile app) / Page not found
- Removed: Patient Portal / Error States (mobile app) / Session expired
- Removed: Patient Portal / Error States (mobile app) / No internet connection
- Removed: Patient Portal / Error States (mobile app) / Something went wrong

## 29-Sep-2026

- Region on practices, dashboard by region, pending and declined invites

## 30-Sep-2026


## 01-Oct-2026

- Added: Global Pages / Login / Invitation email variations
- Added: Provider Portal / Dashboard / Dashboard

## 02-Oct-2026


## 03-Oct-2026


## 04-Oct-2026

- Optimization member Overview rebuilt to the v5 four-tier spec (Needs you now, Summary, Work, Progress, Context) from prompt 03 and its UI reference; Version 1 and the computed Version 2 scrapped, no version toggle
- Shared dashboard kit v2 gained zone labels, needs-you rows, the AI brief with source chips, trend text, stacked and diverging bars, the category grid, the radial score, the Gantt and the person card
- AI brief composed by rules from the mock store (src/lib/brief), tested for the home, free and optimization scopes
- Free member Overview rebuilt to the v5 four-tier spec (Needs you now, Summary, Work, Context) from prompt 02 and its UI reference; Version 1 removed and the free Version toggle dropped, one build in patient-dashboard/ (build note: inlay-patient-dashboard-free-v5.md)
- Added: Provider Portal / Patients / Patient chart Overview (optimization member)
- Added: Provider Portal / Patients / Patient chart Overview (free member)

## 06-Oct-2026

- Figma Hol restyle, two dashboard versions, Inlay brand assets, portal updates
- Merge remote-tracking branch 'origin/main'
- Provider chart row, care gaps widget, diabetes program charts
- Make the chart hover line more visible
- Stronger grid lines, vertical grid on record trend charts
- Lighten grid lines a step
- Colour goal progress rings by how far along they are
- Keep the Activate account label on one line
- Added: Provider Portal / Patient Chart / Dashboard: free member
- Added: Provider Portal / Patient Chart / Dashboard: optimization member
- Added: Provider Portal / Patient Chart / Overview: face sheet
- Added: Provider Portal / Patient Chart / Overview: timeline
- Removed: Provider Portal / Patient Chart / Dashboard: face sheet
- Removed: Provider Portal / Patient Chart / Dashboard: timeline
- Removed: Global Pages / Login / Invitation email variations
- Removed: Provider Portal / Patients / Patient chart Overview (optimization member)
- Removed: Provider Portal / Patients / Patient chart Overview (free member)

## 07-Oct-2026

- Added: Patient Portal / Patient Onboarding / Consent (mobile app)
- Added: Patient Portal / Patient Onboarding / Sign in after creating a password (mobile app)
- Added: Patient Portal / Mobile App: Free Record / Home
- Added: Patient Portal / Mobile App: Free Record / Home: Dr. Patel finished the review
- Added: Patient Portal / Mobile App: Free Record / Home: new results arrived
- Added: Patient Portal / Mobile App: Free Record / Home: first session
- Added: Patient Portal / Mobile App: Free Record / Home: nothing to watch
- Added: Patient Portal / Mobile App: Free Record / Home: everything booked and answered
- Added: Patient Portal / Mobile App: Free Record / Home: record still arriving
- Added: Patient Portal / Mobile App: Free Record / Home: records never connected
- Added: Patient Portal / Mobile App: Free Record / Home: sharing turned off
- Added: Patient Portal / Mobile App: Free Record / Home: cancelled member back on the free record
- Added: Patient Portal / Mobile App: Free Record / Biomarker trend (A1c)
- Added: Patient Portal / Mobile App: Free Record / All trends
- Added: Patient Portal / Mobile App: Free Record / Notifications
- Added: Patient Portal / Mobile App: Record / Record tab
- Added: Patient Portal / Mobile App: Record / Medicines (with dose differences)
- Added: Patient Portal / Mobile App: Record / Allergies
- Added: Patient Portal / Mobile App: Record / Conditions
- Added: Patient Portal / Mobile App: Record / Visits
- Added: Patient Portal / Mobile App: Record / Visit details
- Added: Patient Portal / Mobile App: Record / Tests and orders
- Added: Patient Portal / Mobile App: Record / Documents
- Added: Patient Portal / Mobile App: Record / Immunizations
- Added: Patient Portal / Mobile App: Record / Procedures
- Added: Patient Portal / Mobile App: Record / Added by you
- Added: Patient Portal / Mobile App: Record / Add a medicine (form)
- Added: Patient Portal / Mobile App: Record / Timeline
- Added: Patient Portal / Mobile App: Record / Tell us about a difference
- Added: Patient Portal / Mobile App: To Do / To do tab
- Added: Patient Portal / Mobile App: To Do / Care gap (mammogram)
- Added: Patient Portal / Mobile App: To Do / Lab order
- Added: Patient Portal / Mobile App: To Do / Book with a partner
- Added: Patient Portal / Mobile App: AI Assistant / Assistant
- Added: Patient Portal / Mobile App: AI Assistant / Assistant: AI credit nearly used
- Added: Patient Portal / Mobile App: AI Assistant / Assistant: AI credit used up
- Added: Patient Portal / Mobile App: AI Assistant / Assistant: borrowed from next month
- Added: Patient Portal / Mobile App: Upgrade / Upgrade tab
- Added: Patient Portal / Mobile App: Upgrade / Plan page with checkout
- Added: Patient Portal / Mobile App: Upgrade / Human Flourishing score
- Added: Patient Portal / Mobile App: Optimization Member / Home
- Added: Patient Portal / Mobile App: Optimization Member / Home: bone plan
- Added: Patient Portal / Mobile App: Optimization Member / Home: nothing logged yesterday
- Added: Patient Portal / Mobile App: Optimization Member / Home: dinner not logged
- Added: Patient Portal / Mobile App: Optimization Member / Setup after joining (step 3 of 5)
- Added: Patient Portal / Mobile App: Optimization Member / Plan with Dr. Patel for review
- Added: Patient Portal / Mobile App: Optimization Member / New plan version with Dr. Patel
- Added: Patient Portal / Mobile App: Optimization Member / Plan paused
- Added: Patient Portal / Mobile App: Optimization Member / Plan tab
- Added: Patient Portal / Mobile App: Optimization Member / Diet
- Added: Patient Portal / Mobile App: Optimization Member / Log a meal
- Added: Patient Portal / Mobile App: Optimization Member / Exercise
- Added: Patient Portal / Mobile App: Optimization Member / Yesterday
- Added: Patient Portal / Mobile App: Optimization Member / Progress
- Added: Patient Portal / Mobile App: Optimization Member / History
- Added: Patient Portal / Mobile App: Optimization Member / Assistant: member credit used up
- Added: Patient Portal / Mobile App: Profile and Settings / Profile
- Added: Patient Portal / Mobile App: Profile and Settings / Access (connected records and devices)
- Added: Patient Portal / Mobile App: Profile and Settings / Who has looked at your record
- Added: Patient Portal / Mobile App: Profile and Settings / Membership
- Added: Patient Portal / Mobile App: Profile and Settings / Connect your records

## 08-Oct-2026

- Removed: Patient Portal / Patient Onboarding / Consent
- Removed: Patient Portal / Patient Onboarding / Daily habits
- Removed: Patient Portal / Patient Onboarding / Medications
- Removed: Patient Portal / Mobile App: Record / Timeline

## 09-Oct-2026


## 10-Oct-2026

- Added: Provider Portal / Dashboard / Version 1: work queue (abnormal results)
- Added: Provider Portal / Dashboard / Version 1: medication changes
- Added: Provider Portal / Dashboard / Version 1: overdue orders
- Added: Provider Portal / Dashboard / Version 1: outside care
- Added: Provider Portal / Dashboard / Version 1: care gaps
- Added: Provider Portal / Dashboard / Version 1: reviews due
- Added: Provider Portal / Dashboard / Version 1: urgent
- Added: Provider Portal / Dashboard / Version 1: all
- Added: Provider Portal / Dashboard / Version 2: charting
- Added: Patient Portal / Patient Onboarding / About you (mobile app)
- Added: Patient Portal / Patient Onboarding / Consent: records (mobile app)
- Added: Patient Portal / Patient Onboarding / Consent: texts and signature (mobile app)
- Added: Patient Portal / Patient Onboarding / Your why conversation (mobile app)
- Added: Patient Portal / Patient Onboarding / Record building (mobile app)
- Added: Patient Portal / Patient Onboarding / Returning patient sign in (mobile app)
- Added: Patient Portal / Mobile App: Home (free) / Home
- Added: Patient Portal / Mobile App: Home (free) / Home: first session
- Added: Patient Portal / Mobile App: Home (free) / Home: Dr. Patel finished the review
- Added: Patient Portal / Mobile App: Home (free) / Home: new results arrived
- Added: Patient Portal / Mobile App: Home (free) / Home: readiness 3 of 5
- Added: Patient Portal / Mobile App: Home (free) / Home: readiness 2 of 5
- Added: Patient Portal / Mobile App: Home (free) / Home: nothing to watch
- Added: Patient Portal / Mobile App: Home (free) / Home: everything booked and answered
- Added: Patient Portal / Mobile App: Home (free) / Home: sharing turned off
- Added: Patient Portal / Mobile App: Home (free) / Home: cancelled member back on the free record
- Added: Patient Portal / Mobile App: Home (free) / Notifications
- Added: Patient Portal / Mobile App: Record / Biomarker trend (A1c)
- Added: Patient Portal / Mobile App: Record / Biomarker trend (LDL)
- Added: Patient Portal / Mobile App: Record / Your medicines (with dose differences)
- Added: Patient Portal / Mobile App: Record / Medicine details
- Added: Patient Portal / Mobile App: Record / Outside visit (urgent care)
- Added: Patient Portal / Mobile App: Record / Record item details (procedure)
- Added: Patient Portal / Mobile App: Record / Add to your record (medicine form)
- Added: Patient Portal / Mobile App: To Do / Upcoming appointment
- Added: Patient Portal / Mobile App: To Do / Record review by Dr. Patel
- Added: Patient Portal / Mobile App: Ask Inlay / Ask Inlay
- Added: Patient Portal / Mobile App: Ask Inlay / AI credit nearly used
- Added: Patient Portal / Mobile App: Ask Inlay / AI credit used up
- Added: Patient Portal / Mobile App: Ask Inlay / Borrowed from next week
- Added: Patient Portal / Mobile App: Ask Inlay / Member AI credit used up
- Added: Patient Portal / Mobile App: Upgrade and Plan Set Up / Upgrade tab
- Added: Patient Portal / Mobile App: Upgrade and Plan Set Up / Step 1: goals
- Added: Patient Portal / Mobile App: Upgrade and Plan Set Up / Step 2: goals checked against the record
- Added: Patient Portal / Mobile App: Upgrade and Plan Set Up / Step 3: health profile
- Added: Patient Portal / Mobile App: Upgrade and Plan Set Up / Step 4: establish your baseline
- Added: Patient Portal / Mobile App: Upgrade and Plan Set Up / Step 5: complete your enrollment
- Added: Patient Portal / Mobile App: Upgrade and Plan Set Up / Step 6: payment method
- Added: Patient Portal / Mobile App: Upgrade and Plan Set Up / You're enrolled
- Added: Patient Portal / Mobile App: Upgrade and Plan Set Up / Schedule your tests
- Added: Patient Portal / Mobile App: Upgrade and Plan Set Up / Your plan is ready
- Added: Patient Portal / Mobile App: Optimization Member / Plan version 1 with Dr. Patel
- Added: Patient Portal / Mobile App: Optimization Member / Exercise move
- Added: Patient Portal / Mobile App: Profile and Settings / Connect your records: texts and signature
- Added: Patient Portal / Mobile App: Profile and Settings / Record building after connecting
- Added: Patient Portal / Mobile App: Profile and Settings / Renew sharing
- Removed: Provider Portal / Dashboard / Dashboard
- Removed: Patient Portal / Patient Onboarding / Consent (mobile app)
- Removed: Patient Portal / Mobile App: Free Record / Home
- Removed: Patient Portal / Mobile App: Free Record / Home: Dr. Patel finished the review
- Removed: Patient Portal / Mobile App: Free Record / Home: new results arrived
- Removed: Patient Portal / Mobile App: Free Record / Home: first session
- Removed: Patient Portal / Mobile App: Free Record / Home: nothing to watch
- Removed: Patient Portal / Mobile App: Free Record / Home: everything booked and answered
- Removed: Patient Portal / Mobile App: Free Record / Home: record still arriving
- Removed: Patient Portal / Mobile App: Free Record / Home: records never connected
- Removed: Patient Portal / Mobile App: Free Record / Home: sharing turned off
- Removed: Patient Portal / Mobile App: Free Record / Home: cancelled member back on the free record
- Removed: Patient Portal / Mobile App: Free Record / Biomarker trend (A1c)
- Removed: Patient Portal / Mobile App: Free Record / All trends
- Removed: Patient Portal / Mobile App: Free Record / Notifications
- Removed: Patient Portal / Mobile App: Record / Medicines (with dose differences)
- Removed: Patient Portal / Mobile App: Record / Allergies
- Removed: Patient Portal / Mobile App: Record / Conditions
- Removed: Patient Portal / Mobile App: Record / Visits
- Removed: Patient Portal / Mobile App: Record / Tests and orders
- Removed: Patient Portal / Mobile App: Record / Documents
- Removed: Patient Portal / Mobile App: Record / Immunizations
- Removed: Patient Portal / Mobile App: Record / Procedures
- Removed: Patient Portal / Mobile App: Record / Added by you
- Removed: Patient Portal / Mobile App: Record / Add a medicine (form)
- Removed: Patient Portal / Mobile App: AI Assistant / Assistant
- Removed: Patient Portal / Mobile App: AI Assistant / Assistant: AI credit nearly used
- Removed: Patient Portal / Mobile App: AI Assistant / Assistant: AI credit used up
- Removed: Patient Portal / Mobile App: AI Assistant / Assistant: borrowed from next month
- Removed: Patient Portal / Mobile App: Upgrade / Upgrade tab
- Removed: Patient Portal / Mobile App: Upgrade / Plan page with checkout
- Removed: Patient Portal / Mobile App: Upgrade / Human Flourishing score
- Removed: Patient Portal / Mobile App: Optimization Member / Setup after joining (step 3 of 5)
- Removed: Patient Portal / Mobile App: Optimization Member / Plan with Dr. Patel for review
- Removed: Patient Portal / Mobile App: Optimization Member / Plan paused
- Removed: Patient Portal / Mobile App: Optimization Member / Assistant: member credit used up
- Removed: Patient Portal / Mobile App: Profile and Settings / Who has looked at your record

## 13-Oct-2026

- Upcoming lists only the next two appointments; rebuild web app
- Revert "feat(app): upcoming lists only the next two appointments; rebuild web app"
- Drop the portal access question from add patient; reset saved customizer themes

## 14-Oct-2026

- Epic read-only patient chart, care plan review and practice updates
- Exercise flow, meal photo sheet, to-do card and optimize screens
- Merge P1: exercise flow, meal photo sheet, to-do card and optimize screens
- Exercise videos, energy balance card and home/medicines updates
- Merge P1: exercise videos, energy balance card and home/medicines updates

## 15-Oct-2026

- Tasks module, provider communication and practice updates
- Life-focus onboarding, profile completion and wellbeing updates
- Merge P1: life-focus onboarding, profile completion and wellbeing updates
- Card-style To-do section, remove insight card
- Merge P1: card-style To-do section, remove insight card
- Fit life-focus list, drop snack tab, To-do percentage ring
- Plan Today tab, meals card, chevron to-do, plan tabs without Plan
- To do tab sections as Today-style cards
- Added: Provider Portal / Communication / Communication
- Added: Provider Portal / Tasks / Tasks
- Added: Patient Portal / Mobile App: Optimization Member / Today (plan tab bar)

## 16-Oct-2026

- Merge remote-tracking branch 'origin/main' into P1
- Plan To-do card with done count and percentage ring
- Merge branch 'main' of https://github.com/ankushthakur-glitch/Human-Optimization-Lab
- Plan match, flourishing assessment, schedule confirmation and onboarding updates
- Care plan review page, queue items and bell notifications
- Merge remote-tracking branch 'origin/P1'
- AI bio age column on patients list
- Upgrade plan flow, price card, goals record and chat scale intro
- Connections screens, home connect and tab bar updates
- Rebuild web app after merging P1
- Report viewer, connections cleanup, demo screens removed; rebuild web app
- Imaging rows spaced like biomarker rows; rebuild web app
- Report rows spaced like result rows, percent without a space; rebuild web app
- Added: Provider Portal / Communication / Chats and groups
- Added: Provider Portal / Dashboard / Work queue: abnormal results
- Added: Provider Portal / Patients / Patients (list, status tabs, last sync, send invites)
- Added: Provider Portal / Tasks / Tasks (all and my tasks, task details)
- Added: Provider Portal / Patient Chart / Care plan: review (pending)
- Added: Provider Portal / Patient Chart / Care plan: history
- Added: Provider Portal / Patient Chart / Care plan: changes requested
- Added: Provider Portal / Patient Chart / Appointments: upcoming
- Added: Provider Portal / Patient Chart / Appointments: past
- Added: Provider Portal / Patient Chart / Vitals: trend view
- Added: Provider Portal / Patient Chart / Lab results
- Added: Provider Portal / Patient Chart / Family history
- Added: Provider Portal / Patient Chart / Record building
- Added: Provider Portal / Patient Chart / Sync failed
- Added: Provider Portal / Dashboard / Urgent action needed
- Added: Provider Portal / Dashboard / Medication changes
- Added: Provider Portal / Dashboard / Overdue orders
- Added: Provider Portal / Dashboard / Care gaps
- Added: Provider Portal / Dashboard / Reviews due
- Added: Provider Portal / Dashboard / All types
- Added: Provider Portal / Patients / Patients: filtered by sync failed
- Added: Provider Portal / Patients / Bulk add patients
- Added: Provider Portal / Tasks / Add task
- Added: Patient Portal / Patient Onboarding / Set password
- Added: Patient Portal / Patient Onboarding / About you
- Added: Patient Portal / Patient Onboarding / Consent: records
- Added: Patient Portal / Patient Onboarding / Consent: texts and signature
- Added: Patient Portal / Patient Onboarding / Your why conversation
- Added: Patient Portal / Patient Onboarding / Life questions: intro
- Added: Patient Portal / Patient Onboarding / Life questions: one question
- Added: Patient Portal / Patient Onboarding / Life questions: what matters most
- Added: Patient Portal / Patient Onboarding / Record building
- Added: Patient Portal / Mobile App: Home / Home
- Added: Patient Portal / Mobile App: Home / Notifications
- Added: Patient Portal / Mobile App: Record / Imaging report viewer (echo)
- Added: Patient Portal / Mobile App: Connect / Connect tab (records and devices)
- Added: Patient Portal / Mobile App: Connect / Connect your records
- Added: Patient Portal / Mobile App: Connect / Connect your records: texts and signature
- Added: Patient Portal / Mobile App: Connect / Record building after connecting
- Added: Patient Portal / Mobile App: Upgrade and Plan Set Up / Complete your profile (health questions)
- Added: Patient Portal / Mobile App: Upgrade and Plan Set Up / Your tests are scheduled
- Added: Patient Portal / Mobile App: Optimization Member / Today
- Added: Patient Portal / Mobile App: Optimization Member / Daily review
- Removed: Provider Portal / Patients / Patients (list, health record sync status, bulk import, send invites)
- Removed: Provider Portal / Patient Chart / Lab results: reports
- Removed: Provider Portal / Patient Chart / Lab results: biomarker trends
- Removed: Provider Portal / Patient Chart / Imaging reports
- Removed: Provider Portal / Patient Chart / Vaccines
- Removed: Provider Portal / Patient Chart / Documents
- Removed: Provider Portal / Patient Chart / Record building (sync now)
- Removed: Provider Portal / Patient Chart / Sync failed (retry sync)
- Removed: Patient Portal / Patient Onboarding / Sign in after creating a password (mobile app)
- Removed: Patient Portal / Mobile App: Optimization Member / Home
- Removed: Patient Portal / Mobile App: Optimization Member / Home: bone plan
- Removed: Patient Portal / Mobile App: Optimization Member / Home: nothing logged yesterday
- Removed: Patient Portal / Mobile App: Optimization Member / Home: dinner not logged
- Removed: Patient Portal / Mobile App: Optimization Member / New plan version with Dr. Patel
- Removed: Patient Portal / Mobile App: Optimization Member / Plan tab
- Removed: Patient Portal / Mobile App: Profile and Settings / Connect your records
- Removed: Provider Portal / Dashboard / Version 1: work queue (abnormal results)
- Removed: Provider Portal / Dashboard / Version 1: medication changes
- Removed: Provider Portal / Dashboard / Version 1: overdue orders
- Removed: Provider Portal / Dashboard / Version 1: outside care
- Removed: Provider Portal / Dashboard / Version 1: care gaps
- Removed: Provider Portal / Dashboard / Version 1: reviews due
- Removed: Provider Portal / Dashboard / Version 1: urgent
- Removed: Provider Portal / Dashboard / Version 1: all
- Removed: Provider Portal / Dashboard / Version 2: charting
- Removed: Patient Portal / Patient Onboarding / About you (mobile app)
- Removed: Patient Portal / Patient Onboarding / Consent: records (mobile app)
- Removed: Patient Portal / Patient Onboarding / Consent: texts and signature (mobile app)
- Removed: Patient Portal / Patient Onboarding / Your why conversation (mobile app)
- Removed: Patient Portal / Patient Onboarding / Record building (mobile app)
- Removed: Patient Portal / Patient Onboarding / Returning patient sign in (mobile app)
- Removed: Patient Portal / Mobile App: Home (free) / Home
- Removed: Patient Portal / Mobile App: Home (free) / Home: first session
- Removed: Patient Portal / Mobile App: Home (free) / Home: Dr. Patel finished the review
- Removed: Patient Portal / Mobile App: Home (free) / Home: new results arrived
- Removed: Patient Portal / Mobile App: Home (free) / Home: readiness 3 of 5
- Removed: Patient Portal / Mobile App: Home (free) / Home: readiness 2 of 5
- Removed: Patient Portal / Mobile App: Home (free) / Home: nothing to watch
- Removed: Patient Portal / Mobile App: Home (free) / Home: everything booked and answered
- Removed: Patient Portal / Mobile App: Home (free) / Home: sharing turned off
- Removed: Patient Portal / Mobile App: Home (free) / Home: cancelled member back on the free record
- Removed: Patient Portal / Mobile App: Home (free) / Notifications
- Removed: Patient Portal / Mobile App: Ask Inlay / AI credit nearly used
- Removed: Patient Portal / Mobile App: Ask Inlay / AI credit used up
- Removed: Patient Portal / Mobile App: Ask Inlay / Borrowed from next week
- Removed: Patient Portal / Mobile App: Ask Inlay / Member AI credit used up
- Removed: Patient Portal / Mobile App: Optimization Member / Plan version 1 with Dr. Patel
- Removed: Patient Portal / Mobile App: Profile and Settings / Connect your records: texts and signature
- Removed: Patient Portal / Mobile App: Profile and Settings / Record building after connecting
- Removed: Provider Portal / Communication / Communication
- Removed: Provider Portal / Tasks / Tasks
- Removed: Patient Portal / Mobile App: Optimization Member / Today (plan tab bar)

## 20-Oct-2026

- Reports and schedule modules, provider deactivation; add journey deck 14
- Onboarding record walkthrough screens
- Merge remote-tracking branch 'origin/P1'
- 16 Oct journey changes, flourishing flow, HSA payment; journey deck 15
- Tasks use Assign to instead of Assignee
- Merge remote-tracking branch 'origin/main' into P1
- Merge remote-tracking branch 'origin/main'
- Admin, clinic manager and provider settings modules; portal refinements
- Overview dashboard, chart sticky notes; settings refinements; deliverables 20-Oct-2026
- Added: Provider Portal / Reports / Reports
- Added: Provider Portal / Schedule / Schedule
- Added: Super Admin Portal / Dashboard / Dashboard: all regions
- Added: Super Admin Portal / Settings / Settings home
- Added: Global Pages / Design System / Illustration handoff: usage and downloads
- Added: Provider Portal / Communication / Provider chats
- Added: Provider Portal / Dashboard / Abnormal results
- Added: Provider Portal / Patients / Patients (list, status tabs, last sync)
- Added: Provider Portal / Reports / Reports (report types, period, filters, export)
- Added: Provider Portal / Schedule / Schedule (calendar and list, appointment details)
- Added: Provider Portal / Settings / Settings home
- Added: Clinic Manager Portal / Patients / Add patient
- Added: Clinic Manager Portal / Patients / Patients (list, status tabs, bulk add)
- Added: Clinic Manager Portal / Settings / Settings home
- Added: Clinic Manager Portal / Users / Users: providers tab (list, bulk add)
- Added: Global Pages / Design System / Icon library
- Added: Provider Portal / Patient Chart / Care plan: pending review
- Added: Provider Portal / Patient Chart / Care plan: history, changes requested
- Added: Provider Portal / Patient Chart / Care plan: no plan yet
- Added: Super Admin Portal / Dashboard / Dashboard: one region
- Added: Super Admin Portal / Practices / Add practice
- Added: Super Admin Portal / Practices / Practice details: providers tab
- Added: Super Admin Portal / Practices / Practice details: users tab
- Added: Clinic Manager Portal / Users / Users: non-clinical users tab (list, view and edit side sheet)
- Added: Clinic Manager Portal / Users / Add user
- Added: Clinic Manager Portal / Patients / Bulk add patients
- Added: Super Admin Portal / Settings / Roles and permissions
- Added: Super Admin Portal / Settings / Optimization plans: plan catalogue
- Added: Super Admin Portal / Settings / Optimization plans: test intervals
- Added: Super Admin Portal / Settings / Optimization plans: limits
- Added: Super Admin Portal / Settings / Pricing: membership
- Added: Super Admin Portal / Settings / Pricing: longevity tests
- Added: Super Admin Portal / Settings / AI credit
- Added: Super Admin Portal / Settings / Partners
- Added: Super Admin Portal / Settings / Consent documents
- Added: Super Admin Portal / Settings / Audit log
- Added: Clinic Manager Portal / Settings / Roles and permissions
- Added: Clinic Manager Portal / Settings / Patient flags
- Added: Clinic Manager Portal / Settings / Employer accounts
- Added: Clinic Manager Portal / Settings / Patient invitation: channels
- Added: Clinic Manager Portal / Settings / Patient invitation: reminders
- Added: Clinic Manager Portal / Settings / Alerts
- Added: Clinic Manager Portal / Settings / Audit log
- Added: Provider Portal / Settings / Patient flags
- Added: Provider Portal / Settings / Audit log
- Added: Patient Portal / Login and Authentication / Set password (mobile app)
- Added: Patient Portal / Patient Onboarding / Is this you?
- Added: Patient Portal / Patient Onboarding / Life questions: three to improve
- Added: Patient Portal / Patient Onboarding / Record tour: upcoming appointments
- Added: Patient Portal / Patient Onboarding / Record tour: new medication
- Added: Patient Portal / Patient Onboarding / Record tour: trending the wrong way
- Added: Patient Portal / Patient Onboarding / Your biological age
- Added: Patient Portal / Patient Onboarding / What is driving it
- Added: Patient Portal / Patient Onboarding / Welcome: AI plan match
- Added: Patient Portal / Mobile App: Record / Tell us something
- Added: Patient Portal / Mobile App: Connect / Connect tab
- Added: Patient Portal / Mobile App: Upgrade and Plan Set Up / Step 1: plans updated from your goals
- Added: Patient Portal / Mobile App: Upgrade and Plan Set Up / Step 2: establish your baseline
- Added: Patient Portal / Mobile App: Upgrade and Plan Set Up / Step 3: complete your enrollment
- Added: Patient Portal / Mobile App: Upgrade and Plan Set Up / Step 4: payment method (card, HSA or FSA)
- Added: Patient Portal / Mobile App: Upgrade and Plan Set Up / Tell us about you
- Added: Patient Portal / Mobile App: Upgrade and Plan Set Up / Are you flourishing? (video)
- Added: Patient Portal / Mobile App: Upgrade and Plan Set Up / Flourishing questions
- Added: Patient Portal / Mobile App: Upgrade and Plan Set Up / Your flourishing result
- Added: Patient Portal / Mobile App: Optimization Member / Diet plan
- Added: Patient Portal / Mobile App: Optimization Member / Today's exercise
- Removed: Super Admin Portal / Dashboard / Dashboard (coming soon)
- Removed: Super Admin Portal / Settings / Settings (coming soon)
- Removed: Global Pages / Illustrations / Handoff: usage and downloads
- Removed: Clinic Manager Portal / Patients / Patient onboarding form
- Removed: Clinic Manager Portal / Patients / Patients (list, bulk import)
- Removed: Clinic Manager Portal / Users / Users: providers tab (list, bulk import)
- Removed: Clinic Manager Portal / Users / Users: non-clinical users tab (list, add, view, edit panels)
- Removed: Patient Portal / Mobile App: Record / Tell us about a difference
- Removed: Patient Portal / Mobile App: Optimization Member / Diet
- Removed: Patient Portal / Mobile App: Optimization Member / Exercise
- Removed: Patient Portal / Mobile App: Upgrade and Plan Set Up / Step 2: goals checked against the record
- Removed: Patient Portal / Mobile App: Upgrade and Plan Set Up / Step 3: health profile
- Removed: Patient Portal / Mobile App: Upgrade and Plan Set Up / Step 4: establish your baseline
- Removed: Patient Portal / Mobile App: Upgrade and Plan Set Up / Step 5: complete your enrollment
- Removed: Patient Portal / Mobile App: Upgrade and Plan Set Up / Step 6: payment method
- Removed: Provider Portal / Communication / Chats and groups
- Removed: Provider Portal / Dashboard / Work queue: abnormal results
- Removed: Provider Portal / Patients / Patients (list, status tabs, last sync, send invites)
- Removed: Provider Portal / Patient Chart / Care plan: review (pending)
- Removed: Patient Portal / Patient Onboarding / Set password
- Removed: Patient Portal / Patient Onboarding / About you
- Removed: Patient Portal / Patient Onboarding / Your why conversation
- Removed: Patient Portal / Patient Onboarding / Life questions: what matters most
- Removed: Patient Portal / Mobile App: Connect / Connect tab (records and devices)
- Removed: Patient Portal / Mobile App: Upgrade and Plan Set Up / Complete your profile (health questions)
- Removed: Provider Portal / Reports / Reports
- Removed: Provider Portal / Schedule / Schedule

## 21-Oct-2026

- Merge origin/main into P1
- Biological Age card on the dashboard
- Onboarding flow rework, connect-records and your-why screens, plan and home updates
- Merge branch 'main' of https://github.com/ankushthakur-glitch/Human-Optimization-Lab
- Merge remote-tracking branch 'origin/P1'
- Remove the patient invitation email; patients activate in the app
- Rebuild patient app web export with latest mobile changes
- Baseline info button sits beside the test name
- Checkout matches the baseline plan
- Added: Patient Portal / Patient Onboarding / Connect your health records
- Added: Patient Portal / Patient Onboarding / Updates about your care: texts and signature
- Added: Patient Portal / Patient Onboarding / Your why
- Added: Patient Portal / Patient Onboarding / What matters most
- Added: Patient Portal / Patient Onboarding / Record ready
- Added: Patient Portal / Mobile App: Home / Your biological age
- Added: Patient Portal / Mobile App: Upgrade and Plan Set Up / Step 1: what your plan would work on
- Added: Patient Portal / Mobile App: Upgrade and Plan Set Up / Step 2: what your baseline needs
- Removed: Patient Portal / Login and Authentication / Invitation email (desktop)
- Removed: Patient Portal / Login and Authentication / Invitation email (mobile)
- Removed: Patient Portal / Mobile App: Upgrade and Plan Set Up / Step 1: goals
- Removed: Patient Portal / Patient Onboarding / Consent: texts and signature
- Removed: Patient Portal / Patient Onboarding / Life questions: intro
- Removed: Patient Portal / Patient Onboarding / Life questions: one question
- Removed: Patient Portal / Patient Onboarding / Life questions: three to improve
- Removed: Patient Portal / Patient Onboarding / Record tour: upcoming appointments
- Removed: Patient Portal / Patient Onboarding / Record tour: new medication
- Removed: Patient Portal / Patient Onboarding / Record tour: trending the wrong way
- Removed: Patient Portal / Patient Onboarding / Your biological age
- Removed: Patient Portal / Patient Onboarding / What is driving it
- Removed: Patient Portal / Patient Onboarding / Welcome: AI plan match
- Removed: Patient Portal / Mobile App: Upgrade and Plan Set Up / Step 1: plans updated from your goals
- Removed: Patient Portal / Mobile App: Upgrade and Plan Set Up / Step 2: establish your baseline

## 22-Oct-2026

- Add user link no longer crashes; deliverables sheet 21-Oct-2026
- Every deliverables link opens its own page, not activation
- Drop the biological age trend from the card and sheet
- Paid Patient Dashboard replaces the member home
- Remove the coaching note from the paid home
- Scan food replaces Add photo on Log a meal
- Keep the paid demo session across deep links and refreshes
- Restyle paid home Yesterday strip and Today's meals timeline
- Log a meal How much step uses the approved label-table portion picker
- Planned meals, Log a meal box, Your progress, To do preview
- Your progress cards use icon tiles and a smaller figure
- Log a meal nutrition table columns no longer collapse
- Keep the Ask Inlay hint on one line
- Notifications in provider settings
- Plan Review (Day, Week, Month) on the Plan tab replaces the daily review page
- Outlook tab shows where she is likely to be (screen 36)
- Update log meal, onboarding, progress, charts, home, plan review, tab bar and web export
- Merge origin/P1 into main

## 23-Oct-2026

- Journey_14 screens 28-40: all tests complete, starting point, six-topic Today, topic pages, lift form, measurements sheet, review and yesterday in numbers
- Your history tab on the Plan screen
- Even, roomier spacing between the Plan section tabs
- Your history tab, screens 41-47: week/month/6 months/year history and one history page per topic
- Photo check-in on the Plan screen's Photos tab (Journey_14 screen 49)
- Your progress tab on the Plan screen (Journey_16 screen 39)
- Care tab catalog, screens 52-54: nine categories, an item with what it does and cannot, and booking a time
- V14 paid app as a separate dummy under /app/v14
- Plan outlook and progress screens, history trends, and Today/Plan restructure
- Care price card shows the results time on its own lines below the note
- Five provider dashboard variations at /screens/patients/dashboard/v1..v5
- Yesterday macros as grey tiles; Care item heading smaller, results line stacked
- Care price card as a white card with a teal results footer
- Merge origin/P1 into main
- Practice dashboard and reports, ReUI charts in the provider dashboard variants
- Merge remote-tracking branch 'origin/main'
- Remove photo privacy note from the check-in photos card
- Update enrolled, plan-ready, starting-point, plan member and progress screens
- Merge remote-tracking branch 'origin/P1'
- Update lift, topic, plan outlook and topics
- Make the v14 Plan and Care the main paid flow
- Bring back the previous member Plan and Care as the main paid flow
- Added: Provider Portal / Dashboard / Dashboard: overview and worklist (abnormal results)
- Added: Provider Portal / Dashboard / Dashboard
- Added: Clinic Manager Portal / Dashboard / Practice dashboard (enrollment, activation, encounters, outcomes, alerts, value)
- Added: Clinic Manager Portal / Reports / Reports (enrollment, encounters, outcomes, alerts, value and renewal, membership, care plans)
- Added: Provider Portal / Patient Chart / Lab results: reports
- Added: Provider Portal / Patient Chart / Lab results: lab orders
- Added: Clinic Manager Portal / Settings / Alerts: notifications
- Added: Provider Portal / Settings / Alerts: notifications
- Added: Patient Portal / Mobile App: Upgrade and Plan Set Up / Plan tab (free patient: plans matched to the record)
- Added: Patient Portal / Mobile App: Optimization Member / Home (paid member)
- Added: Patient Portal / Mobile App: Optimization Member / Plan tab: Review (day, week, month), Progress, Photos and Outlook
- Added: Patient Portal / Mobile App: Optimization Member / Log a meal (scan food, voice or typing)
- Added: Patient Portal / Mobile App: Profile and Settings / Care tab: membership
- Removed: Patient Portal / Mobile App: Optimization Member / Log a meal
- Removed: Patient Portal / Mobile App: Profile and Settings / Membership
- Removed: Patient Portal / Mobile App: Upgrade and Plan Set Up / Upgrade tab
- Removed: Provider Portal / Patient Chart / Lab results
- Removed: Patient Portal / Mobile App: Optimization Member / Daily review
- Removed: Provider Portal / Dashboard / Abnormal results
- Removed: Clinic Manager Portal / Settings / Roles and permissions
- Removed: Clinic Manager Portal / Settings / Alerts
- Removed: Patient Portal / Mobile App: Connect / Connect tab

## 27-Oct-2026

- Clinical content console, practice dashboard variations, paid plan cleanup
- Six steps plan builder replaces the 81 plan match in the paid flow
- Plan tab shows the six steps as a grid, filled where her numbers add
- Proactive coach, strength progression, alcohol week, daily weigh-in
- Drink count stepper on Eat's alcohol log; drop label photo and also taking from Medication
- Laboratory opens a list of lab panels to select several and order in one draw
- Alcohol back to the Log drinks card that opens a sheet with the slider input
- Log drinks sheet uses fields for the day and the drink count
- Added: Super Admin Portal / Clinical / Clinical content
- Added: Clinic Manager Portal / Dashboard / Dashboard

## 28-Oct-2026

- Added: Super Admin Portal / Clinical Content / Clinical content home
- Added: Provider Portal / Dashboard / Dashboard variation 1: queue
- Added: Provider Portal / Dashboard / Dashboard variation 2: activity
- Added: Provider Portal / Dashboard / Dashboard variation 3: practice
- Added: Provider Portal / Dashboard / Dashboard variation 4: clinic day
- Added: Provider Portal / Dashboard / Dashboard variation 5: panel
- Added: Clinic Manager Portal / Dashboard / Dashboard variation 1: operations
- Added: Clinic Manager Portal / Dashboard / Dashboard variation 2: activity
- Added: Clinic Manager Portal / Dashboard / Dashboard variation 3: growth
- Added: Clinic Manager Portal / Dashboard / Dashboard variation 4: team
- Added: Clinic Manager Portal / Dashboard / Dashboard variation 5: locations
- Added: Clinic Manager Portal / Reports / Reports (enrollment, encounters, outcomes, alerts, value and renewal, membership)
- Added: Provider Portal / Patient Chart / Care plan: plan
- Added: Provider Portal / Patient Chart / Care plan: quarterly review
- Added: Provider Portal / Patient Chart / Care plan: plan edited by the physician (version 2)
- Added: Provider Portal / Patient Chart / Care plan: history with versions
- Added: Provider Portal / Patient Chart / Sticky notes
- Added: Super Admin Portal / Clinical Content / Catalog: biomarker definitions
- Added: Super Admin Portal / Clinical Content / Catalog: range management
- Added: Super Admin Portal / Clinical Content / Catalog: sex and age rules
- Added: Super Admin Portal / Clinical Content / Protocols and SOPs
- Added: Super Admin Portal / Clinical Content / Rules: alert rules
- Added: Super Admin Portal / Clinical Content / Rules: score weights
- Added: Super Admin Portal / Clinical Content / Forecast thresholds
- Added: Super Admin Portal / Clinical Content / Eval: test-case library
- Added: Super Admin Portal / Clinical Content / Eval: regression gate
- Added: Super Admin Portal / Clinical Content / Eval: version log
- Added: Super Admin Portal / Clinical Content / Evidence: sources and re-review
- Added: Patient Portal / Mobile App: Connect Records / Connect your records
- Added: Patient Portal / Mobile App: Connect Records / Connect your records: texts and signature
- Added: Patient Portal / Mobile App: Connect Records / Record building after connecting
- Added: Patient Portal / Mobile App: Upgrade and Plan Set Up / Plan tab (free patient)
- Added: Patient Portal / Mobile App: Upgrade and Plan Set Up / Sleep apnea questions
- Added: Patient Portal / Mobile App: Upgrade and Plan Set Up / Your sleep result
- Added: Patient Portal / Mobile App: Upgrade and Plan Set Up / Set your starting point
- Added: Patient Portal / Mobile App: Optimization Member / Plan tab: Today
- Added: Patient Portal / Mobile App: Optimization Member / Plan tab: History
- Added: Patient Portal / Mobile App: Optimization Member / Plan tab: Progress
- Added: Patient Portal / Mobile App: Optimization Member / Plan tab: Outlook
- Added: Patient Portal / Mobile App: Optimization Member / Exercise
- Added: Patient Portal / Mobile App: Optimization Member / Lift details and progression (goblet squat)
- Added: Patient Portal / Mobile App: Optimization Member / Eat (log a meal, alcohol)
- Added: Patient Portal / Mobile App: Optimization Member / Sleep
- Added: Patient Portal / Mobile App: Optimization Member / Mind
- Added: Patient Portal / Mobile App: Optimization Member / Medication and supplements
- Added: Patient Portal / Mobile App: Optimization Member / Measure (weigh-in, waist)
- Added: Patient Portal / Mobile App: Optimization Member / Yesterday in numbers
- Added: Patient Portal / Mobile App: Optimization Member / History trends
- Added: Patient Portal / Mobile App: Optimization Member / Exercise history
- Added: Patient Portal / Mobile App: Optimization Member / Eat history
- Added: Patient Portal / Mobile App: Care / Care tab (catalog categories)
- Added: Patient Portal / Mobile App: Care / Category: Laboratory (select panels)
- Added: Patient Portal / Mobile App: Care / Category: Devices and wearables
- Added: Patient Portal / Mobile App: Care / Item: test booked at a visit
- Added: Patient Portal / Mobile App: Care / Item: device shipped home
- Added: Patient Portal / Mobile App: Care / Book a time
- Added: Patient Portal / Mobile App: Profile and Settings / Access (connected records)
- Added: Patient Portal / Mobile App: Profile and Settings / Membership and billing
- Removed: Patient Portal / Mobile App: Optimization Member / Yesterday
- Removed: Patient Portal / Mobile App: Optimization Member / History
- Removed: Patient Portal / Mobile App: Profile and Settings / Access (connected records and devices)
- Removed: Patient Portal / Mobile App: Optimization Member / Exercise move
- Removed: Provider Portal / Patient Chart / Care plan: changes requested
- Removed: Patient Portal / Mobile App: Connect / Connect your records
- Removed: Patient Portal / Mobile App: Connect / Connect your records: texts and signature
- Removed: Patient Portal / Mobile App: Connect / Record building after connecting
- Removed: Patient Portal / Mobile App: Optimization Member / Today
- Removed: Provider Portal / Patient Chart / Care plan: pending review
- Removed: Provider Portal / Patient Chart / Care plan: history, changes requested
- Removed: Super Admin Portal / Settings / Optimization plans: plan catalogue
- Removed: Patient Portal / Mobile App: Optimization Member / Today's exercise
- Removed: Provider Portal / Dashboard / Dashboard
- Removed: Clinic Manager Portal / Reports / Reports (enrollment, encounters, outcomes, alerts, value and renewal, membership, care plans)
- Removed: Patient Portal / Mobile App: Upgrade and Plan Set Up / Plan tab (free patient: plans matched to the record)
- Removed: Patient Portal / Mobile App: Optimization Member / Plan tab: Review (day, week, month), Progress, Photos and Outlook
- Removed: Patient Portal / Mobile App: Optimization Member / Log a meal (scan food, voice or typing)
- Removed: Patient Portal / Mobile App: Profile and Settings / Care tab: membership
- Removed: Super Admin Portal / Clinical / Clinical content
- Removed: Clinic Manager Portal / Dashboard / Dashboard

## 29-Oct-2026


## 30-Oct-2026

- Added: Provider Portal / Dashboard / Dashboard variation 6: briefing
- Added: Provider Portal / Dashboard / Dashboard variation 7: workspace
- Added: Clinic Manager Portal / Settings / Import history
- Added: Clinic Manager Portal / Settings / Import history: patients sheet
- Added: Provider Portal / Settings / Import history
- Added: Provider Portal / Settings / Import history: patients sheet
- Added: Patient Portal / Mobile App: Ask Inlay / Ask Inlay (optimization member)
- Added: Patient Portal / Mobile App: Upgrade and Plan Set Up / Plan tab: what an optimization plan adds (free patient)
- Added: Patient Portal / Mobile App: Upgrade and Plan Set Up / Step 1: your nine opportunities
- Added: Patient Portal / Mobile App: Upgrade and Plan Set Up / Opportunity details (sleep and apnoea)
- Added: Patient Portal / Mobile App: Upgrade and Plan Set Up / Step 2: what all nine need (tests and prices)
- Removed: Super Admin Portal / Practices / Provider adoption
- Removed: Patient Portal / Mobile App: Ask Inlay / Ask Inlay
- Removed: Patient Portal / Mobile App: Upgrade and Plan Set Up / Step 1: what your plan would work on
- Removed: Patient Portal / Mobile App: Upgrade and Plan Set Up / Step 2: what your baseline needs
- Removed: Patient Portal / Mobile App: Upgrade and Plan Set Up / Plan tab (free patient)

## 31-Oct-2026

- Added: Super Admin Portal / Billing / Invoice details
- Added: Super Admin Portal / Billing / Billing dashboard
- Added: Super Admin Portal / Profile / My profile
- Added: Super Admin Portal / Reports / Reports (practices and billing)
- Added: Provider Portal / Billing / Invoice details
- Added: Provider Portal / Billing / Billing overview (view only)
- Added: Provider Portal / Profile / My profile
- Added: Clinic Manager Portal / Billing / Invoice details
- Added: Clinic Manager Portal / Billing / Billing overview
- Added: Clinic Manager Portal / Profile / My profile
- Added: Provider Portal / Patient Chart / Lab results: lab orders (order a test, priced)
- Added: Provider Portal / Billing / Orders
- Added: Provider Portal / Billing / Invoices and statements
- Added: Clinic Manager Portal / Billing / Orders
- Added: Clinic Manager Portal / Billing / Invoices and statements
- Added: Super Admin Portal / Billing / Invoices
- Added: Super Admin Portal / Billing / Vendor payouts
- Added: Super Admin Portal / Billing / Physician review fees
- Added: Super Admin Portal / Billing / Profit and loss
- Added: Super Admin Portal / Settings / Pricing: AI credit top ups
- Added: Super Admin Portal / Settings / Billing: catalogue and pricing
- Added: Super Admin Portal / Settings / Billing: patient payments
- Added: Super Admin Portal / Settings / Billing: cancellations
- Added: Super Admin Portal / Settings / Clinical catalog: biomarkers
- Added: Super Admin Portal / Settings / Clinical catalog: ranges
- Added: Super Admin Portal / Settings / Clinical catalog: sex and age rules
- Added: Super Admin Portal / Settings / Alert rules
- Added: Super Admin Portal / Settings / Test cases
- Added: Patient Portal / Login and Authentication / Invitation email with app download (desktop)
- Added: Patient Portal / Login and Authentication / Invitation email with app download (mobile)
- Added: Patient Portal / Mobile App: Record / Add to your record (supplement form)
- Added: Patient Portal / Mobile App: Profile and Settings / Pay your membership (monthly or yearly)
- Added: Patient Portal / Mobile App: Profile and Settings / Add AI credit (top up)
- Added: Patient Portal / Mobile App: Profile and Settings / Plan settings (reminders, notifications, units)
- Removed: Patient Portal / Mobile App: Record / Add to your record (medicine form)
- Removed: Super Admin Portal / Settings / Pricing: longevity tests
- Removed: Provider Portal / Patient Chart / Lab results: lab orders
- Removed: Super Admin Portal / Clinical Content / Clinical content home
- Removed: Provider Portal / Dashboard / Dashboard variation 1: queue
- Removed: Provider Portal / Dashboard / Dashboard variation 2: activity
- Removed: Provider Portal / Dashboard / Dashboard variation 3: practice
- Removed: Provider Portal / Dashboard / Dashboard variation 4: clinic day
- Removed: Provider Portal / Dashboard / Dashboard variation 5: panel
- Removed: Clinic Manager Portal / Dashboard / Dashboard variation 1: operations
- Removed: Clinic Manager Portal / Dashboard / Dashboard variation 2: activity
- Removed: Clinic Manager Portal / Dashboard / Dashboard variation 3: growth
- Removed: Clinic Manager Portal / Dashboard / Dashboard variation 4: team
- Removed: Clinic Manager Portal / Dashboard / Dashboard variation 5: locations
- Removed: Super Admin Portal / Clinical Content / Catalog: biomarker definitions
- Removed: Super Admin Portal / Clinical Content / Catalog: range management
- Removed: Super Admin Portal / Clinical Content / Catalog: sex and age rules
- Removed: Super Admin Portal / Clinical Content / Protocols and SOPs
- Removed: Super Admin Portal / Clinical Content / Rules: alert rules
- Removed: Super Admin Portal / Clinical Content / Rules: score weights
- Removed: Super Admin Portal / Clinical Content / Forecast thresholds
- Removed: Super Admin Portal / Clinical Content / Eval: test-case library
- Removed: Super Admin Portal / Clinical Content / Eval: regression gate
- Removed: Super Admin Portal / Clinical Content / Eval: version log
- Removed: Super Admin Portal / Clinical Content / Evidence: sources and re-review
- Removed: Provider Portal / Dashboard / Dashboard variation 6: briefing
- Removed: Provider Portal / Dashboard / Dashboard variation 7: workspace

## 03-Nov-2026

- Supplement conflict warning in red; KPI reports for provider and clinic manager
- KPI filters say what they filter and fit the popover
- Welcome and flourishing videos, consent and chat updates; deliverables 02-Nov-2026
- Rebuild web app so the sharing ends banner is gone
- Added: Super Admin Portal / Reports / Reports (channel revenue and margin, vendor performance, AI usage and cost)
- Added: Provider Portal / Billing / Orders (view only)
- Added: Provider Portal / Dashboard / Dashboard: panel (members, conversion, schedule, needs you, tasks, worklist)
- Added: Provider Portal / Reports / Reports (10 Executive Health KPIs, employer, sex and age filters)
- Added: Clinic Manager Portal / Dashboard / Practice dashboard (optimization members, conversion, by provider)
- Added: Clinic Manager Portal / Reports / Reports (10 Executive Health KPIs, employer, sex and age filters)
- Added: Patient Portal / Mobile App: Ask Inlay / Chat history (grouped by category)
- Removed: Patient Portal / Mobile App: Profile and Settings / Renew sharing
- Removed: Provider Portal / Dashboard / Care gaps
- Removed: Provider Portal / Reports / Reports (report types, period, filters, export)
- Removed: Super Admin Portal / Settings / Consent documents
- Removed: Provider Portal / Dashboard / Dashboard: overview and worklist (abnormal results)
- Removed: Clinic Manager Portal / Dashboard / Practice dashboard (enrollment, activation, encounters, outcomes, alerts, value)
- Removed: Clinic Manager Portal / Reports / Reports (enrollment, encounters, outcomes, alerts, value and renewal, membership)
- Removed: Super Admin Portal / Billing / Billing dashboard
- Removed: Super Admin Portal / Reports / Reports (practices and billing)
- Removed: Provider Portal / Billing / Billing overview (view only)
- Removed: Clinic Manager Portal / Billing / Billing overview
- Removed: Provider Portal / Billing / Orders
- Removed: Super Admin Portal / Billing / Physician review fees

## 04-Nov-2026


## 05-Nov-2026

- Added: Provider Portal / Labs / Labs

## 06-Nov-2026


## 07-Nov-2026


## 10-Nov-2026


## 11-Nov-2026


## 12-Nov-2026


## 13-Nov-2026


## 14-Nov-2026


## 17-Nov-2026


## 18-Nov-2026


## 19-Nov-2026


## 20-Nov-2026


## 21-Nov-2026


## 24-Nov-2026


## 25-Nov-2026


## 26-Nov-2026


## 27-Nov-2026


## 28-Nov-2026


## 01-Dec-2026


## 02-Dec-2026


## 03-Dec-2026


## 05-Dec-2026


## 08-Dec-2026


## 09-Dec-2026


## 10-Dec-2026


## 11-Dec-2026


## 12-Dec-2026


## 15-Dec-2026


## 16-Dec-2026


## 17-Dec-2026


## 18-Dec-2026


## 22-Dec-2026


## 23-Dec-2026


## 24-Dec-2026


## 25-Dec-2026


## 26-Dec-2026


## 29-Dec-2026


## 30-Dec-2026


## 31-Dec-2026


## 01-Jan-2027


## 02-Jan-2027

