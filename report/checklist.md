# Practical Personal-Security Checklist

> Standalone reference for Milestone 2 — Everyday Security and Phishing Checks.

## Daily & Account Security Actions

- [ ] **1. Unique Passwords Everywhere**
  - Store every login inside a password manager with randomly generated `14+` character passwords or `4+` word passphrases.
  - Never reuse passwords across email, university portals, banking, shopping, or GitHub.

- [ ] **2. Multi-Factor Authentication (MFA)**
  - Enable an authenticator app (TOTP) or security key/passkey on primary email, banking, cloud consoles, and GitHub.
  - Prefer app/hardware MFA over SMS wherever supported, and treat unexpected MFA prompts as potential credential leaks.

- [ ] **3. Automatic Security Updates**
  - Keep OS (Windows/macOS/Android/iOS), browsers, password managers, and IoT/router firmware updated automatically.
  - Remove unused browser extensions and unmaintained desktop utilities.

- [ ] **4. Careful Link & Sender Verification**
  - Read the actual registrable domain before clicking (watch for lookalike domains such as `campus-portal-verify.example` or double extensions like `.pdf.html`).
  - Never enter credentials or OTP codes from links sent in urgent emails, SMS alerts, or unexpected chat DMs—open a clean browser tab or official app instead.

- [ ] **5. Account Recovery Readiness**
  - Keep a current backup recovery email/phone on critical accounts.
  - Export and store offline printed MFA backup recovery codes in a secure physical location so lost/damaged devices do not cause permanent lockout.

---

## Safe Verification Matrix (Out-of-Band Checks)

| Channel | Common Red Flag | Safe Action (Never Click Message Links) |
|---|---|---|
| **Email** | Lookalike domain, urgent suspension deadline, SPF/DKIM mismatch | Open a new browser tab and visit the service via your saved bookmark or official status page. |
| **SMS / Text** | Plain `http://` link, fake parcel/card lock notice, unknown 10-digit sender | Call the number printed on the back of your card or open the official mobile app directly. |
| **Workplace Chat** | `External Guest` badge, `.pdf.html` double extension, unexpected login link | Confirm with your teammate through a voice call or verified company directory before opening. |

## If You Already Clicked a Suspicious Link
1. Disconnect from untrusted downloads and **do not enter passwords or OTP codes** if you haven't already.
2. **Immediately rotate the password** from a clean device if any credentials were typed, and revoke active browser sessions.
3. **Verify MFA settings and recovery contacts** to make sure an attacker did not register a new authenticator or forwarding rule.
4. Report the message to your IT helpdesk / bank fraud team so others stay protected.

