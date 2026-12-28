# Local Cricket Connect – Phase 2 Starter

Phase 2 scope: foundation, Google sign-in, user profile, user-defined team levels, team creation, and player registration.

## Important
This is a starter implementation for controlled testing, not a production launch. Complete the authentication proof-of-concept and test the Google sign-in popup inside Apps Script HTML Service before inviting real users. Do not store secrets in GitHub.

## Architecture
- UI: Apps Script HTML Service
- Identity: Firebase Authentication with Google provider only
- Backend: Google Apps Script
- Identity verification: Firebase Authentication `accounts:lookup` endpoint
- Database: Google Sheets
- Source control: GitHub + optional clasp

## Files
- `gas/Code.gs`: web app entry and APIs
- `gas/Auth.gs`: Firebase ID token verification and Google-provider enforcement
- `gas/Database.gs`: schema initialization and database helpers
- `gas/UserService.gs`: user upsert
- `gas/TeamService.gs`: team list, level list and audit
- `gas/Index.html`: mobile-first UI
- `gas/appsscript.json`: Apps Script manifest

## Not implemented in Phase 2 starter
Match discovery, match requests, playing XI, innings, live scoring, score correction, public scorecards, notifications, and full player transfer workflow are later phases.

## Security notes
- Firebase ID tokens are sent to the server for every API call and verified server-side.
- The Firebase project must enable Google provider only.
- The Apps Script web app is publicly reachable, but every data API requires a valid Firebase ID token.
- Keep the spreadsheet private to the deploying account.
- The Firebase Web API key is a public client identifier, not a server secret. Restrict it to the required Firebase Authentication APIs where supported.
- Do not deploy production until popup sign-in, account verification, permissions, quotas, and recovery tests pass.
