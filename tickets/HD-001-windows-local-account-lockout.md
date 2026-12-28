# HD-001: Windows 11 local account lockout

**Date:** December 27, 2026 &nbsp;·&nbsp; **Category:** Account access &nbsp;·&nbsp; **Priority:** High (user locked out) &nbsp;·&nbsp; **Status:** Resolved

## Issue
The user couldn't sign in to her Windows profile on a shared laptop because she had forgotten her password. Another household member was the computer's administrator.

## Environment
- **Device:** HP Pavilion Laptop 15-eh3xxx (AMD Ryzen 5 7530U, 16 GB RAM)
- **OS:** Windows 11 Home, version 25H2
- **Accounts:** the user's profile is a **local account**; the administrator signs in with a separate Microsoft account

## Triage
1. Confirmed in **Settings → Accounts → Other users** that the locked profile was a **local account**, not a Microsoft account. That ruled out an online password reset through Microsoft.
2. Weighed the two recovery options:
   - **Security questions:** the user resets the password herself, with nothing lost.
   - **Administrator reset** (Control Panel → User Accounts → Manage another account): always works, but a local account reset this way **loses its saved Windows credentials** (Credential Manager) and any EFS-encrypted files.
3. Chose to try the security questions first because they carry no risk of data loss. The admin reset was the fallback.

## Resolution
1. On the sign-in screen, entered a wrong password to bring up the **Reset password** link.
2. The user answered the three security questions. The first two were accepted; the third was rejected.
3. Instead of falling back to the admin reset, I asked her to check:
   - the **capitalization** of her answer (security-question answers must match exactly), and
   - whether there were **other ways she might have written the answer** when she set it up.
4. Working through those possibilities, she found the correct answer and the reset went through.
5. She set a new password and signed in.

## Verification
- The user signed in to her own profile with the new password.
- Her files, apps and saved credentials were intact, since no admin reset was needed.

## Prevention / follow-up
- Set up a **Windows Hello PIN** (Settings → Accounts → Sign-in options).
- Set up **Windows Hello fingerprint** sign-in.
- She now has two quicker sign-in methods, so she isn't depending on remembering one password.

## Lessons learned
- Check the account type first: local and Microsoft accounts have different recovery paths.
- Use the least destructive fix first. The security questions saved the user's stored credentials, which an admin reset would have wiped.
- When an answer is "wrong," check its exact format (capitalization, spelling, variations) before concluding it's forgotten.

## Screenshots
*Personal information blurred.*

![Device and Windows info](../screenshots/01-system-about.jpg)
*System → About: device and Windows version*

![Other users](../screenshots/02-other-users.jpg)
*Accounts → Other users: the locked profile is a local account*

![Sign-in screen](../screenshots/03-sign-in-screen.jpg)
*The locked profile on the sign-in screen*
