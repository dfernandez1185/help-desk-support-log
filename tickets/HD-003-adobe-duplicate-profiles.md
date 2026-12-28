# HD-003: Adobe subscription not available (duplicate profiles under one email)

**Date:** December 2026 &nbsp;·&nbsp; **Category:** Licensing / identity &nbsp;·&nbsp; **Priority:** Medium (paid software not usable) &nbsp;·&nbsp; **Status:** Resolved

## Issue
The user was paying for an Adobe subscription, but the Adobe app on his laptop wasn't recognizing it.

## Environment
- **Device:** HP Pavilion Laptop 15-eh3xxx, Windows 11 Home
- **Software:** Adobe desktop app with a paid subscription *(add the app name, e.g. Acrobat)*

## Triage
1. Checked which Adobe account the app was signed in to.
2. Found that the user's email address had **two Adobe profiles** under it, and **only one of them held the active subscription**.
3. The app was signed in to the profile **without** the subscription, so it treated him as an unpaid user.

## Resolution
1. Signed out of the Adobe app. *(confirm)*
2. Signed back in with his email and chose the **profile that has the active subscription**.
3. Confirmed the app now showed the subscription.

## Verification
- The app recognized the active subscription and its paid features were available.

## Lessons learned
- One email address can hold more than one profile. When paid software acts unlicensed, check **which account or profile** it's signed in to before reinstalling anything.
- The real cause was the identity, not the software.
