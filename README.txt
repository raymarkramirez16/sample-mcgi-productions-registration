MCGI PRODUCTIONS — EVENT DUTY REGISTRATION PORTAL
=================================================

CONTENTS
- index.html                         Main registration and coordinator pages
- styles.css                         Responsive design, dark/light themes, subtle motion
- script.js                          Registration flow and coordinator demo dashboard
- assets/production-team-hero.png    Main MCGI Productions team artwork
- assets/mcgi-productions-logo.png   MCGI Productions logo for branding/watermarks

LOCAL PREVIEW
1. Extract the ZIP file.
2. Open index.html in Chrome, Edge, or another modern browser.
3. Test the member registration and coordinator pages.

SAMPLE COORDINATOR LOGIN
Full name: Ray Mark Ramirez
Mobile:    09123456789

REGISTRATION FLOW
1. Member enters full name and a valid 11-digit mobile number beginning with 09.
2. Letters and spaces are rejected from the mobile-number field and an error is shown.
3. Only events created by the coordinator appear in member registration.
4. Members can select available events and submit their response.
5. The confirmation page offers a new registration.

IMPORTANT — CURRENT DEMO STORAGE
This version stores events and registrations in the current browser's localStorage.
Records are NOT shared between different phones/computers or browsers. It is not yet
connected to a central database. The sample coordinator login is front-end demo access,
not secure authentication. Do not use this version to collect real personal information
from the public until a shared database and proper coordinator authentication are added.

PUBLISH WITH GITHUB PAGES
1. Create a separate public repository named mcgi-production-portal.
2. Extract this ZIP.
3. Upload the CONTENTS of the mcgi-production-portal folder (not the folder itself)
   to the repository root. Keep the assets folder and its two image files intact.
4. Confirm index.html is visible at the repository root.
5. Open Settings > Pages.
6. Choose Deploy from a branch, select main and /(root), then Save.
7. Wait for GitHub Pages to publish the site.

FOR REAL MULTI-DEVICE REGISTRATION
Connect a shared backend database (for example, Supabase) with server-side coordinator
authentication and row-level security before collecting actual member registrations.
Never place a database service-role key in public website files.
