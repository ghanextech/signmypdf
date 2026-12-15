# Privacy notes — SignMyPDF

## Data minimization

The intended product direction is local-first processing wherever practical. The application should collect only what is required to complete the user-requested operation.

## Project-specific considerations

Keep document bytes in the browser by default. Do not upload documents or store signatures. Explain that placing a visible signature image is not the same as a cryptographic digital signature or a legally qualified electronic signature.

## Contributor requirements

- Do not add telemetry that captures user files, document contents, credentials, or sensitive values.
- If analytics are proposed, document the event schema, retention, opt-out, and consent behaviour in an issue first.
- If a remote service is added, state exactly what data leaves the device and which provider receives it.
- Provide clear controls to delete temporary data and avoid retaining uploads by default.
- Use synthetic or explicitly licensed sample data in tests and screenshots.

This document describes design intent for the project scaffold. The implementation must be reviewed to verify actual privacy behaviour before any privacy claims are made to users.
