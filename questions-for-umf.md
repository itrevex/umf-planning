# Questions for UMF before cutover

1. **Roles and permissions.** Which production roles hold `create_lender`, `create_role`, `delete_role` and the new report/target/holiday permissions? `deleteLender` now needs `create_lender`; in Flask it needed nothing.
2. **Officer names.** Do real loan applications carry officer names? The import checks officers, but only the sanitized data has been checked.
3. **One-time code.** Does the dashboard request the one-time code before calling `disburseLoan`?
4. **Penalty numbers.** Please confirm the real penalty figures once we have run the rehearsal on a copy of production.
5. **Push and email.** Provide the Firebase service account (as `FIREBASE_CREDENTIALS_B64`) and the SMTP server, port, sender and password.
6. **MTN.** Confirm MTN stays off (`MTN_ENABLED=false`) at cutover.
