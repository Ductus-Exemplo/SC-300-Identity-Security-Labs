---
layout: default
title: "Lab 08 — Enable Multi-Factor Authentication"
description: "Implementing Conditional Access MFA for an external guest user in Microsoft Entra ID."
---

# Lab 08 — Enable Multi-Factor Authentication

**Certification:** Microsoft SC-300  
**Platform:** Microsoft Entra ID  
**Focus:** Conditional Access, Guest Authentication, MFA  
**Status:** Completed

## Objective

Configure and validate Multi-Factor Authentication (MFA) using Microsoft Entra Conditional Access, focusing on authentication and resource access for an external guest user.

## Activities

- Used an existing Yahoo guest account invited into Microsoft Entra ID.
- Redeemed the guest invitation using email one-time passcode (OTP) authentication.
- Assigned a Microsoft 365 license and verified Office application visibility.
- Configured a Conditional Access policy requiring MFA.
- Registered Google Authenticator as a TOTP authentication method.
- Tested the guest sign-in flow and successfully completed an MFA challenge.

## Troubleshooting Experience

### Issue 1 — Incorrect Account Selection

**Problem:** During the initial guest sign-in, the browser repeatedly selected my device's existing Outlook account instead of the intended Yahoo guest identity.

**Resolution:** Opened the original guest invitation link in an incognito browser session. This allowed me to proceed with the intended guest account and authenticate using an email one-time passcode.

### Issue 2 — Office Applications Not Visible

**Observation:** After configuring Conditional Access and signing in again, Office applications were no longer visible in the Microsoft 365 app launcher.

**Investigation:** Navigated through the account security/password options and registered a TOTP authentication method using Google Authenticator.

**Outcome:** After signing out and returning through the original tenant invitation link, I received an MFA prompt, authenticated successfully, and regained visibility of the Office applications.

The precise reason for the temporary application visibility issue was not conclusively established.

## Key Takeaways

- Existing browser authentication sessions can interfere with testing different identities.
- Private browsing sessions are useful for isolating authentication tests.
- Email OTP and authenticator-generated TOTP codes serve different authentication purposes.
- Conditional Access policies can enforce MFA for selected users and resources.
- Third-party authenticator applications can support standards-based TOTP authentication when permitted by tenant settings.
- Successful authentication and application authorization are distinct security processes.

## Security Perspective

From an Identity Security and SOC perspective, this exercise demonstrated the importance of validating MFA enforcement for external identities.

Key monitoring considerations include:

- Conditional Access policy evaluation and enforcement.
- MFA registration and authentication method changes.
- Failed and successful guest authentication attempts.
- Unexpected account or authentication-method selection.
- Differences between successful authentication and authorized resource access.

Microsoft Entra sign-in logs and Conditional Access details can provide evidence of authentication requirements, policy outcomes, and sign-in failures.

## Future Improvements

- Examine the guest user's sign-in logs and MFA authentication details.
- Review Conditional Access policy results for successful and failed sign-ins.
- Investigate the original Office application visibility issue.
- Compare Conditional Access MFA with legacy per-user MFA configurations.

## Evidence

![Conditional Access policy configuration](../images/lab-08/lab-08-conditional-access.png)

![Guest authentication method registration](../images/lab-08/lab-08-mfa-registration.png)

![Entra sign-in log showing successful MFA](../images/lab-08/lab-08-signin-success.png)


## Reference

[Microsoft SC-300 — Lab 08: Enable Multi-Factor Authentication](https://microsoftlearning.github.io/SC-300-Identity-and-Access-Administrator/Instructions/Labs/Lab_08_EnableAzureADMultiFactorAuthentication.html)