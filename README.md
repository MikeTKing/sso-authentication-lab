# SSO and Authentication Lab: Okta and Microsoft Entra ID

A hands-on lab covering single sign-on, federation, phishing-resistant authentication and diagnosis of sign-in failures. Built with an Okta Workforce trial, a Microsoft Entra ID tenant and test users only.

## Status

| Area | Status |
|---|---|
| SAML 2.0 SSO | Completed |
| OIDC / OAuth 2.0 authorization code with PKCE | Completed |
| Federation: Entra ID as identity provider for Okta | Completed |
| Phishing-resistant MFA policy in Okta | Completed and tested |
| Entra Conditional Access sign-in risk | Configured in report-only, validated with What If |
| Directory synchronization (Entra Cloud Sync) | **Planned, not yet done** |

## 1. SAML 2.0 SSO

Okta (identity provider) to a SAML test service provider (IAMShowcase), using IdP-initiated sign-on over HTTP-POST. Access is assigned through a group.

- An assigned user signed in successfully. An unassigned user was denied.
- Inspected the assertion: signed response and assertion, audience restriction, validity window and authentication context.

Evidence: [group](01-group-membership.png), [assignment](02-app-assigned-to-group.png), [success](03-analyst-dashboard.png), [denial](04-viewer-denied.png), [success log](05-log-sso-success.png), [denial log](06-log-viewer-unauthorized.png), [redacted assertion](saml-assertion-redacted.xml)

## 2. OIDC and OAuth 2.0 with PKCE

A single-page app integration using only the authorization code grant, tested with oauthdebugger.com.

- Reviewed ID token claims in jwt.ms: issuer, audience, RS256 algorithm, one-hour lifetime and authentication methods (`amr`).
- Token signature validation was not performed in this lab.

Evidence: [PKCE success](09-oidc-pkce-success.png), [unassigned user denied](10-oidc-unassigned-denied.png), [MFA prompt](11-mfa-prompt.png), [ID token claims](12-oidc-id-token-claims.png)

## 3. Federation: Entra ID to Okta

Entra ID added to Okta as an OpenID Connect identity provider, with a domain-based routing rule and just-in-time (JIT) provisioning.

Evidence: [consent](13-federation-consent.png), [JIT user enrolling MFA](16-federation-jit-user-mfa-enrol.png), [dashboard](17-federation-success-dashboard.png)

## 4. MFA, passwordless and risk-based policy

**Okta:** an app sign-in policy requiring a phishing-resistant factor (Okta FastPass or a FIDO2 passkey), applied to the SAML app.

- A federated user with those factors enrolled was allowed.
- A user whose passkey had been removed was challenged and required to set up a security method. The log result was `CHALLENGE`, not `DENY`.

Evidence: [rule conditions](19-phishing-resistant-rule-if.png), [rule requirements](20-phishing-resistant-rule-then.png), [enrolled factors](18-mfa-and-passkey-enrolled.png), [allowed sign-in](21-fed-user-saml-success.png), [allow log](23-log-phishing-resistant-allow.png), [enrollment required](26-analyst-required-to-enrol.png), [challenge log](27-log-analyst-phishing-resistant-challenge.png)

**Entra ID:** configured a sign-in risk Conditional Access policy (high and medium risk, require MFA) in report-only mode and validated its logic with What If. No live risk detection was tested because the only P2 license stayed on the admin account.

Evidence: [users](28-ca-policy-users.png), [resources](29-ca-policy-resources.png), [risk condition](30-ca-policy-signin-risk.png), [grant](31-ca-policy-grant-mfa.png), [report-only](32-ca-policy-report-only.png), [high risk applies](33-whatif-high-risk-applies.png), [no risk does not apply](34-whatif-no-risk-not-applied.png)

## 5. Troubleshooting cases

| Symptom | Cause | Fix |
|---|---|---|
| "Unable to sign in", no matching log events | Wrong Okta org URL ([screenshot](07-troubleshoot-wrong-domain.png)) | Took the exact domain from the admin console URL |
| `INVALID_CREDENTIALS` | Old temporary password used after a reset ([screenshot](08-troubleshoot-invalid-credentials.png)) | Used the new temporary password and changed it |
| Federation token exchange failed with 401; Entra returned `AADSTS7000215` | Client secret ID entered instead of the secret value ([screenshot](14-federation-token-401.png)) | Tested the secret value with PowerShell, then re-entered it in Okta |
| JIT provisioning error on `firstName` | Name and email data missing from the user and token ([screenshot](15-federation-jit-error.png)) | Filled in the user profile, added `given_name` and `family_name` optional claims and API permissions |

Method: reproduce the failure, read the Okta System Log, isolate which side is failing (identity provider, token exchange or provisioning), change the cause, retest.

## Planned next

- Build a Windows Server domain controller, sync a test OU with Entra Cloud Sync, then break and diagnose synchronization.

## Notes on evidence

Secrets, tokens and some identifiers are redacted. All accounts shown are lab test users.
