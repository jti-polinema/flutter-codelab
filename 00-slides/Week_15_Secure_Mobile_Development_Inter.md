---
marp: true
theme: default
paginate: true
size: 16:9
---

<style>
section {
  font-size: 19px;
  padding: 66px 70px 82px 70px;
  color: #1b1b1b;
  background:
    linear-gradient(90deg, #f7941d 0%, #fdb913 100%) 0 0 / 100% 10px no-repeat,
    linear-gradient(155deg, #ffffff 55%, #eef0f2 100%);
  background-repeat: no-repeat;
}
section h1 { font-size: 32px; color: #111; margin: 0.3em 0; border-bottom: none; }
section h2 { font-size: 25px; color: #333; margin: 0.3em 0; }
section h3 { font-size: 20px; color: #1b2a4a; margin: 0.25em 0; }
section p, section ul, section ol { margin: 0.25em 0; }
section ul, section ol { padding-left: 1.25em; }
section li { margin: 0.16em 0; }
section table { font-size: 16px; }
section pre, section code { font-size: 14px; }
section pre { margin: 0.25em 0; line-height: 1.2; }
section blockquote { font-size: 17px; }
section::before {
  content: "POLITEKNIK NEGERI MALANG\A Department of Information Technology";
  position: absolute;
  top: 26px;
  right: 36px;
  width: 360px;
  text-align: right;
  padding-right: 92px;
  white-space: pre;
  font-size: 12px;
  font-weight: 600;
  line-height: 1.45;
  color: #1b2a4a;
  background: url('jti-polinema-logo.png') no-repeat right center / 96px 48px;
  z-index: 10;
}
section::after {
  content: "D4 Teknik Informatika  ·  " counter(page);
  position: absolute;
  left: 0; right: 0; bottom: 0;
  height: 30px;
  padding-left: 200px;
  display: flex;
  align-items: center;
  justify-content: center;
  color: #ffffff;
  font-size: 13px;
  background:
    url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="200" height="30"><text x="100" y="20" text-anchor="middle" font-family="Arial" font-size="13" font-weight="bold" fill="%231b2a4a">jti.polinema.ac.id</text></svg>') no-repeat left top / 200px 30px,
    linear-gradient(to right, #f7941d 0 200px, #1b2a4a 200px 100%);
}
section.lead { justify-content: center; text-align: left; padding-left: 80px; }
section.lead h1 { font-size: 44px; font-weight: 800; color: #111; }
section.lead h2 { font-size: 30px; font-weight: 600; color: #666; margin-top: 0; }
section.lead h3 { font-size: 18px; font-weight: 500; color: #222; margin-top: 16px; }
section.lead p { color: #333; }
section.fit { display: flex; flex-direction: column; justify-content: center; }
section.fit h1 { font-size: 28px; margin: 0.2em 0; }
section.fit h2 { font-size: 23px; margin: 0.2em 0; }
section.fit h3 { font-size: 19px; margin: 0.2em 0; }
section.fit p, section.fit ul, section.fit ol { margin: 0.2em 0; }
section.fit li { margin: 0.12em 0; }
section.fit pre { margin: 0.2em 0; line-height: 1.15; }
section.fit pre, section.fit code { font-size: 12px; }
section.fit blockquote { font-size: 16px; margin: 0.2em 0; }
section.fit table { font-size: 15px; }
</style>

<!-- _class: lead -->

# Week 15
## Secure Mobile Development

**Mobile Programming**

OWASP Mobile Top 10 | Secure Storage | Privacy & Hardening

> Security is not an add-on feature; it is a system property that must be designed, tested, and accounted for.

---

<!-- _class: fit -->

# Learning Objectives

After this session, students are able to:

1. Explain the OWASP Mobile Top 10 and map risks to a Flutter application.
2. Store credentials and sensitive data using secure storage.
3. Manage secrets and configuration without embedding them in source code.
4. Apply API communication security, certificate pinning, and build hardening.
5. Conduct a privacy review, data minimization, and build a risk register.
6. Use AI as a review assistant with documented manual verification.

---

<!-- _class: fit -->

# Where Week 15 Fits

```text
W1–W7   Flutter, API, storage, auth, architecture foundations
   ↓
W8      project review and collaboration quality
   ↓
W9–W12  AI-assisted development, performance, testing
   ↓
W13–W14 CI/CD, deployment, monitoring
   ↓
W15     security review & hardening   ← this session
   ↓
W16     final project expo and technical accountability
```

- Previous weeks asked: does the app run and is it observable?
- This week asks: is the app secure, minimal in data, and resistant to misuse?
- The outcome becomes part of the final project assessment.

---

<!-- _class: fit -->

# Why Mobile Security Is Different

- Devices are held by users and can be lost, rooted, or jailbroken.
- The client cannot be trusted: code can be reverse engineered.
- Public networks enable interception and man-in-the-middle attacks.
- Personal data leaks through cache, logs, clipboard, and screenshots.
- The backend remains the authority; client-side validation alone is insufficient.

> Baseline assumption: **anything shipped to the device can be read**. Real secrets must never live on the client.

---

<!-- _class: fit -->

# Simple Threat Modeling

| Asset | Example threat | Primary control |
|---|---|---|
| Access token | Theft from storage/logs | Secure storage, log redaction, short TTL |
| User data | Unauthorized access, backup leak | Encryption, `allowBackup=false`, minimization |
| API | IDOR, injection, replay | Server authorization, validation, rate limiting |
| App binary | Repackaging, tampering | Obfuscation, integrity checks, pinning |

- Risk is understood as a combination of **likelihood** and **impact**.
- Prioritize high-impact assets: credentials, personal data, and valuable actions.

---

<!-- _class: fit -->

# OWASP Mobile Top 10 (2024)

| Code | Risk | Flutter focus |
|---|---|---|
| M1 | Improper Credential Usage | Embedded or weakly stored tokens/API keys |
| M2 | Inadequate Supply Chain Security | Outdated or unverified dependencies |
| M3 | Insecure Authentication/Authorization | Client-only checks, IDOR |
| M4 | Insufficient Input/Output Validation | Unvalidated input, untrusted data |
| M5 | Insecure Communication | HTTP, disabled pinning, weak TLS |
| M6 | Inadequate Privacy Controls | Excessive data, sensitive logs/analytics |
| M7 | Insufficient Binary Protections | Unobfuscated release, easy tampering |
| M8 | Security Misconfiguration | Debug enabled, excess permissions, open backup |
| M9 | Insecure Data Storage | Tokens in SharedPreferences/plain files |
| M10 | Insufficient Cryptography | Home-made crypto, hardcoded keys |

---

<!-- _class: fit -->

# M1 & M9: Credentials and Data Storage

- Credentials include access tokens, refresh tokens, API keys, and session cookies.
- `SharedPreferences` stores plain text and can be read on a rooted device.
- Secure storage uses the OS-managed **Keystore/Keychain**.
- Tokens must still be short-lived, revocable, and never written to logs.
- Sensitive in-memory data should be minimized and cleared on logout.

> Encrypting a file without a sound key strategy only creates a false sense of security.

---

<!-- _class: fit -->

# Secure Storage in Flutter

```dart
import 'package:flutter_secure_storage/flutter_secure_storage.dart';

class TokenStore {
  TokenStore(this._storage);

  final FlutterSecureStorage _storage;

  static const _accessKey = 'access_token';
  static const _refreshKey = 'refresh_token';

  Future<void> save(String access, String refresh) async {
    await _storage.write(key: _accessKey, value: access);
    await _storage.write(key: _refreshKey, value: refresh);
  }

  Future<String?> readAccess() => _storage.read(key: _accessKey);

  Future<void> clear() async {
    await _storage.delete(key: _accessKey);
    await _storage.delete(key: _refreshKey);
  }
}
```

- Use platform-appropriate options (Keystore on Android, Keychain on iOS).
- Wrap it in an abstraction so it is testable and replaceable.

---

<!-- _class: fit -->

# Token Lifecycle

```text
Login → short-lived access token + protected refresh token
     → API call with access token
     → 401 → refresh → new token
     → logout / new device → revoke & delete locally
```

- A short access-token lifetime reduces the window of misuse.
- Refresh tokens belong in secure storage and must be rotated by the server.
- Synchronize revocation on the backend at logout or password change.
- Never put tokens in URLs, query strings, or log messages.

> Test the 401, expired-token, and failed-refresh paths — not only the happy path.

---

<!-- _class: fit -->

# Secrets Management

| Location | Assessment | Note |
|---|---|---|
| Hardcoded in Dart | Insecure | Easily extracted from the binary |
| Committed `.env` | Insecure | Git history still keeps the value |
| `--dart-define` | Configuration | Compiled in, not a secret store |
| CI/CD secret | Good for builds | Never print it in pipeline logs |
| Backend secret manager | Most secure | Keys never reach the client |

- Separate configuration per environment (dev/staging/production).
- Prefer a backend proxy with scoped credentials for sensitive API keys.
- Key rotation and access auditing are ongoing operations, not one-time tasks.

---

<!-- _class: fit -->

# Communication Security

- Require HTTPS/TLS; reject cleartext traffic in platform configuration.
- Use a network security config to restrict domains and trusted CAs.
- Keep certificate validation enabled; never disable it to "speed up development".
- Consider certificate/public-key pinning for high-risk data.
- Apply timeouts, bounded retries, and error handling that does not leak internals.

> Pinning is defense in depth, not a substitute for correct TLS and server authorization.

---

<!-- _class: fit -->

# Certificate Pinning with Dio

```dart
import 'dart:io';
import 'package:dio/dio.dart';
import 'package:dio/io.dart';

Dio buildPinnedDio(List<int> pinnedCaBytes) {
  final context = SecurityContext(withTrustedRoots: false)
    ..setTrustedCertificatesBytes(pinnedCaBytes);

  return Dio()
    ..httpClientAdapter = IOHttpClientAdapter(
      createHttpClient: () {
        final client = HttpClient(context: context);
        client.badCertificateCallback = (_, __, ___) => false;
        return client;
      },
    );
}
```

- Store the pinned certificate/CA as an asset and update it under control.
- A `badCertificateCallback` that always returns `true` nullifies TLS.
- Test both the success path and the failure path (unknown certs must be rejected).

---

<!-- _class: fit -->

# Certificate Rotation and Common Pitfalls

- Prepare a **backup pin** before the primary certificate expires.
- Document validity period, ownership, and the rotation procedure.
- Pinning the leaf certificate is more brittle than pinning a public key/CA.
- Avoid pinning third-party domains you do not control.
- Ensure the app update mechanism is not locked out during rotation.

> Pinning without a rotation plan can cut every user off from the service.

---

<!-- _class: fit -->

# API Security

- Authorization is checked on the server for every object and action (prevent IDOR).
- Validate input on the server; client validation is for UX only.
- Use strong authentication, short-lived tokens, and rate limiting.
- Apply least privilege and access auditing.
- Do not rely on unguessable IDs, hidden buttons, or obfuscation as security controls.

> The most common vulnerability is not "broken cryptography" but missing authorization.

---

<!-- _class: fit -->

# Build Hardening

```bash
flutter build appbundle --release \
  --obfuscate \
  --split-debug-info=build/symbols

flutter build apk --release --obfuscate \
  --split-debug-info=build/symbols
```

- Obfuscation makes symbols harder to read; it is not encryption and not a substitute for other controls.
- Keep symbol files to symbolicate production stack traces.
- Ensure `debuggable` is off and `allowBackup` is configured safely.
- Review permissions, `exported` components, and network configuration before release.
- Re-test the release build after obfuscation.

---

<!-- _class: fit -->

# Supply Chain and Dependencies

```bash
flutter pub outdated
flutter pub deps --style=compact
```

- Pin dependency versions and review changes during upgrades.
- Check licenses, popularity, maintenance, and package provenance.
- Avoid unmaintained packages for security-critical functions.
- Automate dependency audits in CI (Week 13) for continuity.
- Treat code and dependencies as part of the attack surface.

---

<!-- _class: fit -->

# Privacy and Data Minimization

| Classification | Example | Storage |
|---|---|---|
| Public | Catalog content | Normal cache is acceptable |
| Internal | Non-sensitive preferences | Limited local storage |
| Confidential | Transaction history | Encrypted, strict access |
| Restricted | Tokens, health data | Secure storage, short retention |

- Collect only the data required for functions explained to the user.
- Apply purpose limitation, consent, retention, and data-deletion rights.
- Align practice with personal data protection law and institutional policy.
- Remove test and personal data from artifacts, logs, and repositories.

---

<!-- _class: fit -->

# Logging, Screenshots, and Clipboard

```dart
import 'dart:developer' as developer;
import 'package:flutter/foundation.dart';

void logEvent(String event) {
  if (kDebugMode) {
    developer.log(event, name: 'app.debug');
  }
}
```

- Never log tokens, passwords, personal payloads, or signed URLs.
- Disable verbose logging in release builds.
- Use `FLAG_SECURE` (Android) or an equivalent control for sensitive screens.
- Restrict clipboard use and clear sensitive values after use.
- Redact logs before sharing them with AI tools or third-party services.

---

<!-- _class: fit -->

# Practice: Security Review Flow

```text
1 Inventory assets & endpoints
2 Static review (code, manifest, dependencies)
3 Dynamic testing on your own build
4 Record findings + evidence + risk level
5 Harden and fix
6 Re-test (regression)
7 Update the risk register
```

- Use the OWASP MASVS/MASTG as a framework, not an empty checklist.
- Every finding must be reproducible or have explainable evidence.
- Distinguish findings, hypotheses, and recommendations.
- Document risk-acceptance decisions and their rationale.

---

<!-- _class: fit -->

# Finding Format and Risk Register

| Field | Content |
|---|---|
| ID | SEC-001 |
| Finding | Token stored in SharedPreferences |
| Evidence | File location/redacted value, reproduction steps |
| Impact | Session theft on a rooted device |
| Likelihood | Medium |
| Severity | High |
| Mitigation | Move to secure storage, rotate tokens |
| Status | Open / fixed / accepted |

> A risk register is a living document; update it after fixes and re-testing.

---

<!-- _class: fit -->

# AI-Assisted Security Review

AI can help: map findings to OWASP, form hypotheses, and suggest controls.

Before sharing context:

1. Remove tokens, credentials, personal data, and private URLs.
2. Share only the minimum relevant code excerpt.
3. Ask for findings with rationale, impact, and verification steps.
4. Verify every finding against real code and a real build.
5. Document accepted and rejected findings with reasons.

> AI is not accountable for security decisions; the student signs off on the review.

---

<!-- _class: fit -->

# Verifying AI Findings

- Does the finding refer to code that actually exists?
- Are there false positives caused by missing context?
- Are there missed false negatives?
- Do the recommendations still apply to the current package version?
- Does the fix introduce new risks?
- Is there a test or reproduction evidence?

> AI output is an *input* to review, not proof of security.

---

<!-- _class: fit -->

# Security Testing

- Unit tests for storage abstractions and token logic.
- Widget tests for login state, expired sessions, and access denial.
- Integration tests for refresh, logout, and pinning failure.
- Negative tests: invalid input, accessing another user's object, revoked tokens.
- Ensure tests do not depend on production credentials.

```dart
test('logout clears tokens', () async {
  final store = FakeTokenStore();
  await store.save('access', 'refresh');
  await store.clear();
  expect(await store.readAccess(), isNull);
});
```

---

<!-- _class: fit -->

# Case Study: Token in Logs

A user reports session takeover after submitting a bug report.

```text
A Dio interceptor prints the Authorization header on every request,
including in release builds; the bug report included a captured log.
```

Discuss:

- What is the root cause, and which controls failed?
- How do you limit impact: rotation, revocation, and auditing?
- What code changes and tests prevent recurrence?
- How do you report the incident without widening the leak?

---

<!-- _class: fit -->

# Week 15 Assignment

In the portfolio repository, create `15-week-15-secure-mobile-development/`:

1. `README.md` with objectives, scope, and result summary.
2. `docs/threat-model.md` with assets, threats, and controls.
3. `docs/security-review.md` with findings, evidence, and mitigations.
4. `docs/risk-register.md` with residual risks and decisions.
5. Real hardening in code: secure storage, secrets, logs, builds.
6. Tests or verification evidence for each high-priority fix.
7. `screenshots/` with redacted evidence.

---

<!-- _class: fit -->

# Evidence and Rubric

| Component | Indicator | Weight |
|---|---|---:|
| Risk analysis | Relevant and complete threat model | 25% |
| Finding quality | Clear evidence, impact, and reproduction | 25% |
| Hardening | Correct, safe, and tested fixes | 25% |
| Testing & verification | Adequate negative and regression tests | 15% |
| Documentation & reflection | Technical decisions explained | 10% |

- Grades come from the quality of reasoning and verification, not the number of findings.
- Include an AI section: prompt, redacted context, AI findings, and final decisions.

---

<!-- _class: fit -->

# Core Principles

## Minimize
> Store and transmit as little data as possible.

## Protect
> Secure storage, TLS, and server-side authorization for valuable assets.

## Verify
> Every finding and fix must be tested, not assumed.

## Accountability
> AI assists the review; the student decides and documents.

---

<!-- _class: fit -->

# References

- [OWASP Mobile Top 10](https://owasp.org/www-project-mobile-top-10/)
- [OWASP MASVS](https://mas.owasp.org/MASVS/)
- [OWASP MASTG](https://mas.owasp.org/MASTG/)
- [Flutter: Security](https://docs.flutter.dev/security)
- [flutter_secure_storage](https://pub.dev/packages/flutter_secure_storage)
- [Android network security config](https://developer.android.com/privacy-and-security/security-config)
- [Indonesia Personal Data Protection Law No. 27/2022](https://peraturan.bpk.go.id/Details/229798/uu-no-27-tahun-2022)
- [MobSF](https://github.com/MobSF/Mobile-Security-Framework-MobSF)

---

<!-- _class: lead -->

# Secure by Design

## Security is proven, not claimed.

Review the risk, fix what matters, re-test, and document the decision.
