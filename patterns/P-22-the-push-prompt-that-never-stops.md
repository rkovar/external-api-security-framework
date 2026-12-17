# P-22 The push prompt that never stops

**Domain:** API-03 Identity, authentication and non-human identity  
**Controls:** API-03.8, API-09.4, API-09.5, API-12.6

## The anti-pattern

The second factor is chosen for adoption rather than resistance to attack: SMS or voice OTP as the default, email OTP, push without number matching, or a legacy MFA server whose version does not support number matching. Push prompts have no rate limit and no risk-based blocking. An attacker who knows the password repeatedly triggers prompts until the user approves one, then moves to other accounts with elevated permissions. A tenant believes it has number matching while a remote-access path still uses the legacy Approve/Deny prompt.

## The real-world case

Uber's official account describes a contractor whose password was likely bought after malware on a personal device. The attacker "repeatedly tried to log in", the contractor received a two-factor approval request each time, and "eventually, however, the contractor accepted one". The attacker then reached other employee accounts with elevated permissions [R47]. NIST SP 800-63B-4 lists authentication fatigue as an attack in which an attacker causes repeated authentication requests to be sent to get the subscriber to approve. It says out-of-band verifiers that send push notifications should limit the rate or total number of prompts since the last successful authentication. It treats SMS and PSTN out-of-band as restricted authenticators, and OTP and out-of-band codes as not phishing-resistant [R30]. ASVS 5.0 requires rate limiting for push notifications to prevent push bombing, with number matching as an additional mitigation [R14]. CISA's table places FIDO/WebAuthn and PKI as resistant to phishing, push bombing, SS7 and SIM swap. App-based OTP and push with number matching resist push bombing but not phishing, and SMS and voice are a last resort [R35].

Microsoft's number matching documentation says number matching is enabled for all Authenticator push notifications. It then lists exceptions: older AD FS adapter versions and older NPS extension versions show the Approve/Deny experience, and number matching is not enforced with Azure MFA Server [R44]. Microsoft's study of accounts with suspicious activity found failure rates in its leaked-credential sample of 1.66% for SMS, 0.99% for Authenticator OTP and 0.97% for Authenticator push [R36]. That study is observational and its population already used MFA, so it does not make SMS useless. CISA's position that any MFA is better than no MFA remains true [R35].

## Target configuration

- Use FIDO2/WebAuthn security keys and passkeys for phishing resistance, and PKI-based methods where the organisation already has them [R35].
- Use number matching as an interim step for push, and restrict SMS and voice to allow-listed cases with risk monitoring [R30].
- Limit the rate or total number of push prompts sent to a user since the last successful authentication, and block or lock the account on repeated denials [R30] [R14].
- Inventory the method mix per user and tenant. Inventory AD FS, NPS and MFA server versions, and measure number-matching coverage per authentication path [R44].
- Give users a way to report an unexpected prompt instead of approving it. Alert on prompts that are denied and then approved.
- Report prompts per user per minute and the method mix as KRIs (API-12.6).

## How to test

- Sample the registered methods across tenants and users, and record SMS, voice and email OTP usage for high-risk roles.
- Check the version of every AD FS, NPS and MFA server deployment. Any path showing the legacy Approve/Deny prompt is a finding.
- Trigger repeated prompts for a test identity and confirm that the limit blocks further prompts and alerts the SOC.
- Search the SIEM for prompts denied and then approved within the same session.
- Attempt push bombing against a test account under written rules of engagement.

## What success looks like

- 100% of high-risk users have a phishing-resistant factor.
- 100% of push prompts use number matching, and no path shows the legacy Approve/Deny prompt.
- 100% of push paths enforce a prompt rate limit.
- Zero SMS or voice factors as the default for high-risk roles.
- Prompts denied and then approved are alerted within five minutes.

## Verification

**External scanning (None).** No scanner sees the factor type, the prompt behaviour or the version of an MFA server.

- Do not use scanner output as evidence

**Agentic red team, ARTEX-class (None).** It can trigger prompts for a test identity, but it cannot judge whether the factor choice is adequate for the organisation.

- Do not use a red-team pass as evidence of factor strength
- Use it only to confirm that the test identity's rate limit works

**Other evidence.** Identity provider method inventory, AD FS and NPS version inventory, number-matching coverage report, prompt-rate test

## Standards anchors

OWASP API2:2023; OWASP ASVS 5.0 V6; NIST SP 800-63B-4; CISA Implementing Phishing-Resistant MFA
