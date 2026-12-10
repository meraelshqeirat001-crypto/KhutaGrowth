# KhutaGrowth | خطى النمو

A bilingual Arabic/English, mobile-friendly Progressive Web App supporting parent and child-health nursing observation for children aged 1–5 years.

## Deploy to GitHub Pages
1. Create a public GitHub repository named `KhutaGrowth`.
2. Upload the contents of this ZIP (not the enclosing folder) to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
5. Open the published Pages URL. On supported devices, use the browser's **Add to Home Screen** option.

## Included features
- Child profile with automatic age calculation and Toddler / Preschool classification (supported age: 1–5 years).
- Developmental milestone checklist with four clearly identified core areas (gross/fine motor, language/communication, social-emotional, independence/self-care) plus cognition/learning as an additional area.
- Three-state milestone recording: not assessed, observed, not yet observed / discuss concern.
- Per-domain and overall numeric completion percentages.
- Age-filtered home play and learning activities.
- Sleep and bedtime routine tracker.
- Daily behavior log for mood, activity, appetite, social interaction and notes.
- Early concern alerts based on items explicitly marked not yet observed or needing discussion, plus caregiver concern and regression logging.
- Parent education, nursing assessment form, and a consolidated nurse/family summary that can be copied, downloaded or printed.
- Local data storage, JSON backup and restore.
- PWA manifest, updated service worker and app icons.

## Data and privacy
This release stores data locally in the browser on the device. Export backups regularly. Clearing browser/site data may remove records. Do not enter unnecessary identifying or sensitive information.

The Firebase settings area is a configuration placeholder only. Cloud synchronization and authentication are **not implemented**. Before adding cloud storage, configure authentication, strict Firestore security rules, data minimization, encryption, consent and an appropriate privacy review. Never commit private credentials or sensitive child data to a public repository.

## Clinical safety
The milestone checklist is an educational observation aid, not a validated screening instrument or diagnostic tool. A skill marked "not yet observed" is a prompt to review context and discuss persistent concerns with a qualified professional; it is not a diagnosis or proof of developmental delay. Any loss of previously acquired skills or persistent caregiver concern should prompt professional assessment. Sudden changes or acute symptoms require appropriate medical care.

Milestone wording is intentionally broad and should be reviewed against current local pediatric guidance and validated screening recommendations before formal clinical use.
