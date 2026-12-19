# Camp Projects Control

Schedule and scope control for multiple camp projects. Installable web app (PWA) for iPhone, Android and desktop.

- **App:** https://mirza-1969.github.io/camp-projects-control/
- **User manual:** https://mirza-1969.github.io/camp-projects-control/help.html

## Features

- Portfolio view with On track / At risk / Critical status
- Weighted planned vs actual progress, SPI and finish delay
- Activities with baseline and forecast timeline bars
- Scope variations with cost (AED), time impact and approval status
- Procurement tracker: required-on-site vs expected delivery, supplier, PO and value
- Risk register with probability x impact scoring
- Weekly, schedule and risk reports to send by WhatsApp or email
- Activity dependencies and late-material knock-on delay
- Issues log (HSE, quality, RFI, permits)
- Change history, weekly trend, archive with restore, backup and restore
- Roles: viewer, editor, admin
- Shared live data for approved team members via Firebase

## Files

| File | Purpose |
|---|---|
| `index.html` | The app |
| `help.html` | Searchable user manual |
| `config.js` | Firebase connection (`null` = data saved on the device only) |
| `firestore.rules` | Security rules to publish in Firebase |
| `sw.js`, `manifest.webmanifest`, `icon-*.png` | PWA install and offline support |

## Setup

1. **Host:** Settings > Pages > Deploy from a branch > `main` / root.
2. **Firebase:** create a project, enable Firestore and Email/Password authentication.
3. **Rules:** publish the contents of `firestore.rules` in Firestore > Rules.
4. **Connect:** register a web app in Firebase and put its config object in `config.js`.
5. **Members:** create each user in Authentication, then add a document to the `members` collection with their User UID as the document ID and a `role` field: `viewer`, `editor` or `admin` (missing means viewer).

## Security

- This repository is public. Never commit passwords, service account keys or project data.
- The Firebase web config is designed to be public. Access is controlled by `firestore.rules`.
- Viewers read only, editors add, edit and archive, admins can also delete permanently and restore backups. All members see all projects.
- The history log is create-only in the rules, so entries cannot be edited or deleted from the app.

## Development

No build step. Run `python3 -m http.server` and open `http://localhost:8000`.
