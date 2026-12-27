# BenBa TalentFit Website — Setup Guide

**Legal entity:** BenBa Consultancy Services Private Limited  
**Website brand:** BenBa TalentFit  
**Tagline:** Engineering Talent. Intelligent Hiring. Organisational Excellence.  
**Contact:** info@bcsltd.in | +91 90421 22970  
**Current canonical URL used in the page:** https://www.bcsltd.in/

This package contains a responsive, single-page B2B website, the supplied BenBa logo, and a Google Apps Script endpoint for recording enquiries in Google Sheets and notifying `info@bcsltd.in`.

## 1. Package contents

```text
benba_talentfit_site/
├── index.html                 # Complete responsive website
├── README.md                  # This setup guide
├── Code.gs                    # Google Apps Script for enquiry capture
└── assets/
    └── benba-logo.webp        # Supplied BenBa logo
```

Keep the `assets` folder beside `index.html`. The website references the logo with the relative path `assets/benba-logo.webp`.

## 2. Website architecture / sitemap

The deliverable is a single-page landing website. The navigation links scroll to these sections:

| Navigation / section | Purpose | Main conversion action |
|---|---|---|
| Home | Positioning, founder experience, process promise | Book a discovery call |
| About | Founder-led approach and company introduction | Speak with BenBa |
| Services | Seven service lines and their scope | Submit a mandate |
| Industries | Automotive, manufacturing, oilfield, EPC and software/AI | Discuss a hiring need |
| TECH-FIT | Seven-part assessment framework | Request a diagnostic |
| Recruitment workflow | Seven delivery steps | Discuss a mandate |
| Diagnostic | Paid one-role entry offer | Request the diagnostic |
| FAQ | Vendor objection, screening, timing, guarantee, diagnostic credit and data questions | Contact BenBa |
| Contact | B2B enquiry form, email, phone and WhatsApp | Send enquiry |
| Privacy & Fair Hiring | Short website data-handling and fair hiring summary | Contact for a data request |

### Main navigation

`Home | About | Services | Industries | TECH-FIT | FAQ | Contact`

The sticky navigation becomes a collapsible menu on small screens. A floating WhatsApp link and mobile bottom CTA are included.

## 3. Brand and content decisions

- The blue and white palette is based on the supplied blue BenBa wordmark and star. The logo's multicolour mark is used as a subtle brand accent.
- "BenBa TalentFit" is used as the website/service brand. The legal entity is shown in the footer as **BenBa Consultancy Services Private Limited**.
- No customer logos, testimonials or client endorsements are displayed.
- The 24+ years founder experience statement is based on information provided for the company sales kit. Before publication, verify the founder's exact roles, employers, dates, qualifications and achievements. Do not add past-employer names or claim that any named company is a BenBa client without evidence and permission.
- TECH-FIT is described as BenBa's working assessment framework, not an externally accredited qualification or a guarantee of job performance.
- The site avoids guaranteed "10X" performance claims. It explains the role-calibration, evidence and human-validation process instead.
- Indicative service fees from the sales kit are not published as a binding web rate card. Confirm scope, price, GST and terms in each written proposal.

## 4. Preview the website locally

You can preview the page without installing a server:

1. Extract the ZIP file to a folder on Windows 11.
2. Open the extracted folder in File Explorer.
3. Double-click `index.html` to open it in Chrome or Edge.
4. Check desktop and mobile layouts by resizing the browser window.
5. Click the WhatsApp button. It should open a chat to `+91 90421 22970` with a pre-filled message.

For a local web-server preview, open PowerShell in the project folder and run:

```powershell
py -m http.server 8000
```

Then open `http://localhost:8000/` in the browser. Press `Ctrl+C` in PowerShell to stop the server.

The enquiry form will remain in an unconfigured state until the Google Apps Script URL is added in Step 6.

## 5. Create the Google Sheet

1. Sign in to the Google account that should own BenBa's enquiry records.
2. Create a new Google Sheet named **BenBa Website Enquiries**.
3. Copy the Sheet ID from its URL. In a URL like `https://docs.google.com/spreadsheets/d/THIS_IS_THE_SHEET_ID/edit`, copy the text between `/d/` and `/edit`.
4. Keep the Sheet private. Share it only with authorised BenBa team members. Do not enable public link access.
5. The Apps Script creates a tab named `Enquiries` and writes the header row automatically on the first submission.

## 6. Configure Google Apps Script

1. In the Sheet, open **Extensions → Apps Script**.
2. In the Apps Script editor, open `Code.gs` (or create a script file named `Code`).
3. Replace the editor contents with the supplied `Code.gs` file.
4. Replace this line:

```javascript
const SPREADSHEET_ID = 'PASTE_YOUR_GOOGLE_SHEET_ID_HERE';
```

with your real Sheet ID, keeping the quotation marks.

5. Confirm the notification email is correct:

```javascript
const NOTIFY_TO = 'info@bcsltd.in';
```

6. Click **Save**.
7. Set the Apps Script project time zone to **Asia/Kolkata** in Project Settings if available.
8. Use **Deploy → New deployment**.
9. Select the deployment type **Web app**.
10. Set **Execute as: Me** (the Google account that owns the Sheet and script).
11. Set **Who has access: Anyone** if this is permitted by your Google account or Workspace administrator. This makes the endpoint publicly callable by the website. If the option is unavailable, ask the Workspace administrator or use a controlled backend instead.
12. Click **Deploy** and complete Google's authorisation prompts for Sheets and Mail.
13. Copy the deployed web app URL. It should end with `/exec` (not `/dev`).

Google's official deployment instructions: https://developers.google.com/apps-script/guides/web

## 7. Connect the website form

1. Open `index.html` in VS Code.
2. Search for:

```javascript
const GOOGLE_APPS_SCRIPT_URL = 'PASTE_YOUR_GOOGLE_APPS_SCRIPT_WEB_APP_URL_HERE';
```

3. Replace the placeholder with the full deployed `/exec` URL, for example:

```javascript
const GOOGLE_APPS_SCRIPT_URL = 'https://script.google.com/macros/s/REPLACE_WITH_YOUR_DEPLOYMENT_ID/exec';
```

4. Save `index.html`.
5. Upload `index.html`, `README.md` and the `assets` folder to your hosting provider's public web root. Keep the relative folder structure unchanged.

### How the form integration works

- The form validates required fields in the browser.
- It POSTs the fields to the Google Apps Script web app using a hidden iframe, avoiding a browser CORS preflight in this form pattern.
- `Code.gs` validates and limits field lengths, applies a basic honeypot and short duplicate-burst check, appends the enquiry to the private Google Sheet and sends a notification email with `MailApp` to `info@bcsltd.in`.
- The Apps Script response sends a completion message to the parent website window. The page then displays a confirmation or error message.
- If email notification fails because of a quota or mail-service issue, the enquiry can still be saved in the Sheet. The Sheet is the primary record; check it during testing.

Google documentation:
- Web apps and `doPost`: https://developers.google.com/apps-script/guides/web
- Mail service: https://developers.google.com/apps-script/reference/mail

## 8. Test the form before launch

Run at least these tests using non-sensitive sample data:

1. Submit a valid test enquiry. Confirm a new row appears in `Enquiries`.
2. Confirm `info@bcsltd.in` receives the notification email.
3. Confirm the success message appears on the page.
4. Submit with a missing required field. Browser validation should stop submission.
5. Submit an invalid email. Browser validation should stop submission.
6. Submit a second request immediately with the same email and phone. The server has a short duplicate-burst check; test its response.
7. Test the page in Chrome on desktop and on an Android phone.
8. Check the WhatsApp button and phone/email links.
9. After testing, remove test records or mark them clearly as test entries.

## 9. Updating the website

- **Phone / WhatsApp:** Search in `index.html` for `919042122970` and `+91 90421 22970`.
- **Email:** Search for `info@bcsltd.in`.
- **Registered office:** Search for `1st Floor, Shop No. 6A/9`.
- **CIN / GSTIN:** Update the trust note only from current company records.
- **Website/domain:** If the final domain is not `www.bcsltd.in`, update the canonical link, Open Graph URL/image and JSON-LD URL in the `<head>` section.
- **Founder biography:** Replace or expand only with verified details approved for publication.
- **Services and industries:** Edit the relevant cards and the `ALLOWED_SERVICES` / `ALLOWED_INDUSTRIES` arrays in `Code.gs` together if dropdown options change.
- **Brand:** Replace `assets/benba-logo.webp` with an optimised version of the approved logo, retaining the filename or updating the HTML paths.
- <a Class="brand" href="#home">
- <img src="assets/benba-logo.webp"(https://github.com/benil223-lang/bcsltd/blob/69aa2211db2644ffa57f778dfd7d79a8898104ad/benba-logo.webp)

## 10. Security, privacy and compliance checklist

This is a lead-generation website starter, not a complete enterprise recruitment platform or legal compliance certification.

Before using it with live enquiries:

- Have an Indian privacy/legal adviser review the privacy notice, consent wording, data retention schedule, data-subject request process and applicable DPDP obligations.
- Keep the Google Sheet private and restrict editor access.
- Do not collect CVs or candidate identity documents through this corporate enquiry form.
- Do not place Google credentials, OAuth tokens, Sheet passwords or private API keys in `index.html`.
- Use HTTPS for the production domain.
- Add a suitable anti-spam layer (for example, CAPTCHA or a server-side rate-limited backend) before broad public promotion. The supplied honeypot and duplicate-burst check are basic controls, not robust bot protection.
- Review Apps Script execution logs, quotas and notification delivery periodically.
- Set up regular exports/backups of the enquiry Sheet and define who can delete records.
- Ensure candidate profiles are shared with employers only through an appropriate permission process; maintain human review for AI-assisted assessment.
- Review all company identifiers and published claims before launch.

The site's privacy section is a short summary only. It must not be represented as a complete legal privacy policy until approved and expanded for the actual processing activities.

## 11. WhatsApp integration

The floating WhatsApp button uses the official click-to-chat pattern:

`https://wa.me/919042122970?text=...`

The number is in international format with the `+`, spaces and punctuation removed. The pre-filled message is: “Hello BenBa team, I would like to discuss a technical hiring requirement.” Visitors must tap Send in WhatsApp; opening the link does not send a message automatically.

WhatsApp help: https://faq.whatsapp.com/5913398998672934/

## 12. Deployment checklist

- [ ] Logo loads correctly from `assets/benba-logo.webp`.
- [ ] Desktop and mobile navigation work.
- [ ] Every navigation link scrolls to the correct section.
- [ ] Service, TECH-FIT and FAQ copy is approved.
- [ ] Founder biography and 24+ years statement are verified.
- [ ] CIN, GSTIN, email, phone and office address are confirmed.
- [ ] No unapproved client logos or endorsements appear.
- [ ] WhatsApp click-to-chat works.
- [ ] Google Sheet is private and Apps Script endpoint is deployed.
- [ ] Valid test form submissions appear in the Sheet.
- [ ] Email notifications reach `info@bcsltd.in`.
- [ ] Privacy notice and legal terms have been reviewed.
- [ ] HTTPS is enabled on the production domain.
- [ ] Backups, form monitoring and an enquiry-response owner are assigned.

---

**BenBa Consultancy Services Private Limited**  
CIN: U85499TZ2026PTC040994  
GSTIN: 33AAPCB1947B1ZX  
Registered office: 1st Floor, Shop No. 6A/9, VIP Nagar, CBE Main Rd, Mettupalayam, Coimbatore – 641301, Tamil Nadu, India.  
Website: https://www.bcsltd.in/ · Email: info@bcsltd.in · Phone / WhatsApp: +91 90421 22970
