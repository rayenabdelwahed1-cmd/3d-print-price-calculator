3D PRINT PRICE CALCULATOR — PWA PACKAGE

Files:
- index.html: your calculator, with its original calculation and invoice logic preserved
- manifest.webmanifest: installable-app settings
- service-worker.js: offline app-shell caching
- icons/: Android home-screen icons

DEPLOYMENT
1. Upload the CONTENTS of this folder to a static HTTPS host (for example, GitHub Pages or Netlify).
2. Open the public HTTPS address on Android using Chrome.
3. Open Chrome's menu (⋮) and choose "Install app" or "Add to Home screen".
4. Launch it from the new home-screen icon. After the first successful online load, the app shell is cached for offline opening.

IMPORTANT DATA NOTE
The app is public by link, but each visitor has their own local browser storage.
Rates, saved invoices and calculator settings are NOT shared between users and are not synchronized between devices.
Clearing the browser's site data can erase locally saved rates and invoices. Consider keeping invoice copies separately.


PDF INVOICES
Open a saved or newly created invoice and press 'Save invoice as PDF'. In the print dialog, choose 'Save as PDF' (on Android, use the printer/destination selector if needed).

ONGOING CLIENT PROJECTS
Create a client project, then add each print job as it is completed. The project keeps a running balance and records the part name, quantity, filament weight/material, print duration, work time and price. Use "Finish & create invoice" to create one final invoice for the complete project. Project records are stored locally in this browser/device.
