# skpay v2

Android payment dashboard project. The repository is a staging workspace; no live deployment is configured.

## Safety and release requirements
- Keep credentials, personal payment data and local databases out of Git.
- Device-reported payment information is not settlement confirmation.
- Real wallet credit requires independently confirmed settlement, exact order matching and duplicate protection.
- Preserve existing account-isolation and unverified-payment regression tests.
- Do not publish an APK or replace a live server until the release has passed Android compilation and integration testing.

Current status: repository initialized; Android and backend source migration incomplete.
