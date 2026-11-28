# Security Policy - SEH World

## About this project

SEH World is a personal website made by **Soufyane El Haddaoui**, hosted on **GitHub Pages**.
Accounts and data are managed with **Google Firebase** (Authentication + Firestore).
There is no custom backend server.

Live site: https://souf2002yane.github.io/SEH-WORLD/

## Supported Versions

SEH World is a website, not a versioned library. There is only one live version:

| Version | Supported |
| ------- | ------------------ |
| Live site (GitHub Pages - main branch) | ✅ Yes - This is the only supported version |
| Old commits / Forks | ❌ No - Please use the live site only |

We fix security issues directly on the live site (main branch).

## What we protect

- **User accounts:** Managed by Google Firebase Authentication. We never see your password. Passwords are hashed by Firebase.
- **User data:** Name, points, level and comments are stored in Firestore. Only your **name and points** are public in the Leaderboard. Your email is never shown to other users.
- **No secret keys in the code:** Only the public Firebase web config is used in the site. Secret keys are never committed to GitHub.
- **HTTPS:** The site is served over HTTPS via GitHub Pages (Enforce HTTPS is enabled).
- **Cookies:** We use a cookie banner. Analytics and advertising cookies only load if you accept them. See our [Privacy Policy](https://souf2002yane.github.io/SEH-WORLD/PRIVACY.html).

## What we do NOT do

- We do not ask you for your password by email or message. Firebase handles password reset.
- We do not ask you for bank cards, ID numbers, or SMS codes.
- We do not sell your personal data.

If someone asks you for these things pretending to be SEH World, it is a scam. Please report it.

## Reporting a Vulnerability

If you find a security problem in SEH World, please report it privately. **Do not publish it publicly** before we fix it.

**How to report:**
1. Send an email to: **souf2002yane@gmail.com**
2. Subject: `[SECURITY] SEH World - Short description`
3. Include in your email:
   - The page / URL where you found the issue (example: `GAME.html`)
   - Steps to reproduce it
   - Screenshots if possible (without showing other users' private data)
   - Your browser and device

**What to expect:**
- We will reply to confirm we received your report within **7 days**.
- If the issue is confirmed, we will fix it on the live site as soon as possible and tell you when it is fixed.
- If the issue is not a security issue (example: a simple display bug), we will tell you and you can report it via the [Contact page](https://souf2002yane.github.io/SEH-WORLD/CONTACT.html).
- Please do not test with real users' accounts, do not delete or modify other users' data, and do not try to overload the site.

## For users - How to stay safe

1. Use a strong password, different from your other accounts.
2. Never share your password with anyone.
3. Use "Forgot password" on the login page if you forget it.
4. Log out on shared devices.
5. If you see a strange comment, spam, or a link that looks dangerous in STORIES, do not click it. Report it from the Contact page.

## Contact

Security reports: souf2002yane@gmail.com
General questions: [Contact Us](https://souf2002yane.github.io/SEH-WORLD/CONTACT.html)
Privacy: [Privacy Policy](https://souf2002yane.github.io/SEH-WORLD/PRIVACY.html)
Terms: [Terms of Use - CGU](https://souf2002yane.github.io/SEH-WORLD/CGU.html)

© 2026 Soufyane El Haddaoui - SEH World - Made in Morocco 🇲🇦