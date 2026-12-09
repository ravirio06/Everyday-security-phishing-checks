# Milestone 2 — Everyday Security and Phishing Checks

**Live View-Only Report & Checklist:** https://ravirio06.github.io/Everyday-security-phishing-checks/  
**Repository:** https://github.com/ravirio06/Everyday-security-phishing-checks

> All examples, domains (`.example`), phone numbers (`+1-555-01xx`), emails (`@example.edu`), and card digits (`****0000`) in this project use **100% fictional dummy values** for safe educational demonstration.

---

## Pass Checklist Coverage

1. **Read three fictional messages** — Fictional email, SMS, and workplace chat scenarios documented with dummy data.
2. **Name one suspicious feature in each and explain uncertainty** — Specific red flag identified per message along with why initial evidence alone leaves uncertainty and how to verify safely out-of-band.
3. **Write five practical personal-security actions** — Actionable guidance covering **unique passwords**, **MFA**, **updates**, **link checks**, and **recovery**.
4. **Use dummy values in screenshots** — All mock message visuals and preview cards strictly use dummy identifiers (`example.edu`, `.example`, `****0000`, `+1-555-0148`).

---

## Part 1: Three Fictional Messages & Uncertainty Analysis

### Message 1 — Fictional University IT Account Suspension Email
- **From:** `IT Helpdesk <it-support@campus-portal-verify.example>`
- **To:** `alex.student@example.edu` *(dummy address)*
- **Subject:** `URGENT: Verify Campus Account Within 2 Hours`
- **Excerpt:** *"Unusual sign-in detected on your student portal. Click `https://campus-portal-verify.example/login-reset` within 2 hours to confirm your password or your account will be suspended."*
- **Suspicious Feature:** **Lookalike External Domain + Artificial Urgency.** The sender domain (`campus-portal-verify.example`) does not match the official `example.edu` university domain, and the 2-hour lockout deadline pressures the recipient to act without checking.
- **Why Uncertainty Exists:** A legitimate IT team might occasionally use a third-party cloud vendor or send automated security alerts with short deadlines, while sender display names (`"IT Helpdesk"`) are trivial to spoof. Inspecting message headers (`SPF`/`DKIM`/`DMARC`) or checking the institution's official login portal directly (typed from a saved bookmark) resolves the uncertainty safely.

### Message 2 — Fictional Bank Fraud SMS Alert
- **Sender ID:** `+1-555-0148` *(dummy number)*
- **Excerpt:** *"DemoBank Alert: Card ending ****0000 charged $418.90 at ELECTRO-HUB. Did not authorize? Tap `http://demobank-secure.example/confirm?id=99102` to cancel now."*
- **Suspicious Feature:** **Unsolicited Sign-In Link over Plain HTTP on an Unofficial Domain.** Asking a customer to tap an external `http://` link (`demobank-secure.example`) to "cancel" a charge is a classic credential-harvesting and OTP-interception pattern.
- **Why Uncertainty Exists:** Real banks do send automated SMS fraud alerts from short codes, and victims sometimes worry a real $418.90 charge is in progress. Because SMS sender numbers can be spoofed and an SMS snippet cannot prove domain ownership, the recipient cannot be 100% certain from the text alone—verification should happen strictly by opening the official banking app or calling the phone number printed on the physical card.

### Message 3 — Fictional Colleague File-Share Chat DM
- **From:** `Jordan Lee (External Guest)` *(dummy name)*
- **Excerpt:** *"Hey, quick check—can you review `Q4_Roster_Summary.pdf.html` before 4 PM? Sign in here: `https://docs-preview-auth.example/view?doc=0042`"*
- **Suspicious Feature:** **Misleading Double Extension (`.pdf.html`) + Third-Party Sign-In Prompt.** Naming a file `.pdf.html` disguises an executable web/credential-phishing page as a PDF, while routing sign-in through an unrecognized host (`docs-preview-auth.example`).
- **Why Uncertainty Exists:** A colleague might genuinely share an urgent document using an unfamiliar export tool, or their real account may have been impersonated by an external `"Guest"` profile with an identical display name. Confirming out-of-band via voice call or verified internal directory removes the ambiguity before clicking.

---

## Part 2: Five-Action Personal-Security Checklist

| # | Area | Practical Action |
|---|---|---|
| **1** | **Unique Passwords** | Use a trusted password manager to generate unique `14+` character passwords/passphrases for every account so a single breach never exposes banking, email, or GitHub logins. |
| **2** | **Multi-Factor Authentication (MFA)** | Enable authenticator-app TOTP or hardware/passkey MFA (avoiding SMS-only fallback where stronger options exist) on email, banking, cloud, and code repositories. |
| **3** | **Updates** | Enable automatic security updates across operating systems, web browsers, extensions, and mobile apps to patch known vulnerabilities quickly. |
| **4** | **Link Checks** | Inspect the full registrable domain before clicking, verify `https://` + exact spelling, and open sensitive portals via bookmarks or official apps rather than message links. |
| **5** | **Recovery** | Set up verified recovery contacts, store printed/offline MFA backup recovery codes securely, and test recovery paths periodically so losing a phone never causes permanent lockout. |

### Out-of-Band Verification Matrix
- **Email alerts:** Verify sender headers and navigate manually via saved bookmarks rather than email buttons.
- **SMS alerts:** Confirm transaction alerts inside the official bank app or by calling the number on the card back.
- **Chat file links:** Verify double extensions (`.pdf.html`) or `External Guest` requests via voice call or internal directory.
- **Full printable checklist:** See [report/checklist.md](report/checklist.md).

---

## Visual Preview (Dummy Data Only)

![Annotated Fictional Phishing Examples](docs/assets/dummy_phishing_examples.png)

## Repository Structure

```text
everyday-security-phishing-checks/
├── docs/
│   ├── index.html                        # Live view-only report & interactive checklist (GitHub Pages)
│   └── assets/
│       └── dummy_phishing_examples.png   # Annotated dummy phishing message cards
├── report/
│   └── checklist.md                      # Printable Markdown checklist & incident verification notes
├── .gitignore
└── README.md
```
