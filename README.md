# SecureVault
 
**A secure, biometric-enabled iOS login system built with Clean Architecture, Swift Concurrency, and a fully tested authentication layer — not a tutorial app, a working case study in how real session security is built.**
 
## Skills demonstrated
 
- **Clean Architecture** — Domain layer with zero Apple-framework imports, fully unit-testable in isolation
- **Modern Swift Concurrency** — actors, `async`/`await`, `Sendable`, used deliberately rather than sprinkled everywhere
- **Secure storage & biometric auth** — Keychain-backed credentials, Face ID/Touch ID via a protocol-based authenticator
- **Protocol-oriented, dependency-injected design** — every external dependency (network, Keychain, biometrics) is swappable behind a protocol
- **Disciplined testing** — Swift Testing, precise test-double taxonomy (Stub/Spy/Fake), every branch of every ViewModel traced and covered
- **CI/CD** — GitHub Actions running an actual build-and-test pipeline on every push and PR, with secrets kept out of source control
 
## Why this project exists
 
Most portfolio apps that mention "Face ID" just call `LAContext.evaluatePolicy` and stop there. SecureVault exists to show the layer underneath that: the distinction between **authentication** (proving who you are), **authorization** (what you're allowed to do), **session management** (staying signed in safely over time), **secure storage** (where secrets actually live), and **biometric unlocking** (a *local* convenience layer on top of all of the above, not a replacement for it). A reviewer going through this repo should see those concerns handled as separate, deliberate pieces — not tangled together.
 
## Features
 
- Email/password sign up, login, logout, forgot password, and session restore on launch
- Actor-based session management with access + refresh token lifecycle (single-flight refresh, so concurrent 401s don't trigger duplicate refresh calls)
- Keychain-backed secure credential storage
- Face ID / Touch ID biometric unlock, built on a protocol-based authenticator
- Automatic app lock on backgrounding *(in progress)*
- Step-up re-authentication before sensitive actions — a simple re-prompt-for-Face-ID gate, no hardware signing required *(in progress)*
 
**Bonus / optional, beyond the core login system:**
- Secure Enclave–backed cryptographic signing via CryptoKit — device attestation, demoed locally (no live server-side verification, to stay in scope for an iOS-focused portfolio) *(optional)*
- Security Center UI with an activity log *(optional)*
 
---
 
## Architecture
 
Clean Architecture, split so each layer can be tested and swapped independently:
 
```
SecureVault
├── App            SecureVaultApp, AppCoordinator, AppCompositionRoot
├── Features        Authentication, BiometricLock, Dashboard, SecurityCenter
│                   (SwiftUI Views + @MainActor @Observable ViewModels)
├── Domain          Entities, UseCases, RepositoryProtocols
│                   (pure Swift — no UIKit/SwiftUI/Foundation-framework imports,
│                    fully unit-testable without touching a real screen)
├── Data            Repositories, Networking, DTOs
│                   (implements Domain's repository protocols against real APIs)
├── Security        KeychainService, BiometricAuthenticator,
│                   SecureEnclaveService, SessionManager
└── Core            Networking primitives, Errors, Logging, Extensions
```
 
**Dependency direction:** `Features → Domain ← Data`. Features and Data both depend on Domain's protocols; Domain depends on nothing Apple-specific. This is what makes a `SignUpViewModel` testable with a `SpySignUpUseCase` instead of a real network call — the ViewModel only ever knows about `SignUpUseCaseProtocol`, never the concrete `SignUpUseCase` or what's behind it.
 
---
 
## Concurrency model
 
Modern Swift concurrency throughout — no completion-handler soup:
 
| Component | Isolation | Why |
|---|---|---|
| ViewModels | `@MainActor @Observable` | UI state must be touched from the main thread; `@Observable` drives SwiftUI updates |
| `SessionManager` | `actor` | Holds mutable token/refresh state; an actor serializes access so two concurrent 401s can't both kick off a refresh |
| Repository protocols | `async throws`, `Sendable` | Cross actor/task boundaries safely |
| `KeychainService` | plain synchronous `throws` | `SecItemAdd`/`SecItemCopyMatching` are blocking C APIs with no async form — marking the wrapper `async` without actually offloading the call would be decoration, not real concurrency |
| Genuinely heavy/blocking work (e.g. the optional Secure Enclave signing demo) | `Task.detached(priority: .utility)` internally | Frees the calling actor to handle other work while the blocking call runs elsewhere — used selectively, not as a default wrapper for every synchronous call |
 
---
 
## Sign up / login → session flow
 
```
 User                ViewModel              UseCase            Repository           SessionManager        KeychainService
  │                     │                      │                    │                      │                     │
  │  submit()           │                      │                    │                      │                     │
  ├────────────────────►│                      │                    │                      │                     │
  │                     │  execute(email,pwd)  │                    │                      │                     │
  │                     ├─────────────────────►│                    │                      │                     │
  │                     │                      │  signUp(email,pwd) │                      │                     │
  │                     │                      ├───────────────────►│                      │                     │
  │                     │                      │                    │  HTTPS → backend API │                     │
  │                     │                      │                    │◄─ AuthSession ───────┤                     │
  │                     │                      │◄── AuthSession ────┤                      │                     │
  │                     │                      │  start(with: session)                     │                     │
  │                     │                      ├───────────────────────────────────────────►                     │
  │                     │                      │                    │                      │  save(accessToken)  │
  │                     │                      │                    │                      ├────────────────────►│
  │                     │                      │                    │                      │  save(refreshToken) │
  │                     │                      │                    │                      ├────────────────────►│
  │                     │                      │                    │                      │  save(expiresAt)    │
  │                     │                      │                    │                      ├────────────────────►│
  │                     │◄──── (success) ──────┤                    │                      │                     │
  │◄── onSignUpSuccess ─┤                      │                    │                      │                     │
```
 
A failed call anywhere in that chain surfaces as a typed domain error (`SignUpError`, `ForgotPasswordError`, …) mapped to a specific, user-facing message in the ViewModel — never a raw `error.localizedDescription` shown to the user, and never silently swallowed.
 
---
 
## Token refresh / session restore flow
 
```
 App launch                SessionManager                     KeychainService
     │                          │                                    │
     │  restoreSession()        │                                    │
     ├─────────────────────────►│                                    │
     │                          │  read(accessToken), read(refreshToken), read(expiresAt)
     │                          ├───────────────────────────────────►│
     │                          │◄────────── saved values (or nil) ──┤
     │                          │                                    │
     │                 ┌────────┴────────┐
     │                 │ expired or close │
     │                 │   to expiring?   │
     │                 └────────┬────────┘
     │                     yes  │  no
     │              ┌───────────┴───────────┐
     │              ▼                       ▼
     │   refresh via backend          use existing session
     │   (single-flight — an          as-is
     │    in-flight refresh is
     │    awaited, not duplicated,
     │    because SessionManager
     │    is an actor)
     │              │                       │
     │              ▼                       ▼
     │        save new tokens        restore UI as "logged in"
     │        to Keychain
```
 
The single-flight guarantee here is the actual payoff of making `SessionManager` an actor rather than a plain class: two views that both independently ask "am I still logged in?" at launch can't race each other into firing two refresh requests.
 
---
 
## Biometric authentication flow
 
```
 ViewModel          EnableBiometricLoginUseCase       BiometricAuthenticator        LAContext
    │                        │                               │                          │
    │  execute()             │                               │                          │
    ├───────────────────────►│                               │                          │
    │                        │  authenticate(reason:)         │                          │
    │                        ├──────────────────────────────►│                          │
    │                        │                               │  canEvaluatePolicy()      │
    │                        │                               ├─────────────────────────►│
    │                        │                               │◄── available? ───────────┤
    │                        │                               │  evaluatePolicy() (async) │
    │                        │                               ├─────────────────────────►│
    │                        │                               │◄── success / LAError ────┤
    │                        │◄── Bool / BiometricsError ────┤                          │
    │◄── result ─────────────┤                               │                          │
```
 
Biometric unlock is a *local convenience* gate in front of a session that's already established through the normal sign-in flow above — it never replaces the Keychain/token-based session itself, only guards access to it.
 
---
 
## Testing
 
- **Framework:** [Swift Testing](https://developer.apple.com/documentation/testing) (`@Test`, `#expect`) rather than XCTest, used throughout the ViewModel/UseCase layer.
- **Test doubles, named precisely:**
  - **Stub** — returns a fixed canned value, no logic, no call tracking.
  - **Spy** — records what it was called with (call count, arguments received) so the test can assert on that afterward. This is what most of this codebase's test doubles actually are, even where an earlier pass named one `Mock...` out of habit.
  - **Fake** — has real, working (if simplified) logic behind it, e.g. an in-memory stand-in for a real store — reserved for cases where there's actual behavior worth simulating, not just a canned answer.
- **"Trace every path" methodology** — every `if`/`guard`/`catch` branch in a ViewModel gets its own test, including the branch that should *never* call the dependency at all (e.g. `SignUpViewModel`'s password-mismatch guard is tested by asserting the use case's call count is `0`, not just by checking the error message).
- Because `Domain` has no Apple-framework imports, every use case and ViewModel is testable with plain Spies/Stubs — no real Keychain, network, or biometric hardware involved in the test suite.
 
---
 
## CI/CD
 
GitHub Actions runs on every push and pull request to `main`:
 
1. **Build** — `xcodebuild build` against a generic iOS Simulator destination, to catch compile errors fast.
2. **Test** — `xcodebuild test` against a concrete, bootable simulator destination, actually executing the Swift Testing suite (a generic destination can build but can't run tests).
 
`FirebaseConfig.swift` is generated at CI time from a GitHub Secret (`FIREBASE_API_KEY`) rather than committed to the repo, so no credential ever lives in source control.
 
---
 
## Tech stack
 
Swift 5 · SwiftUI · Swift Concurrency (actors, `async`/`await`, `Sendable`) · Swift Testing · Keychain Services · LocalAuthentication · CryptoKit *(optional bonus feature)* · GitHub Actions
 
---
 
## Project status
 
This project is actively being built in public as a learning/portfolio exercise — the core login + biometric system below is the primary showcase; the bonus row is exploratory extra credit.
 
**Core — the actual showcase (biometric login + secure login system):**
 
| Area | Status |
|---|---|
| Architecture skeleton | ✅ Done |
| Auth/session domain (sign up, login, logout, forgot password, restore session) | ✅ Done |
| Networking layer | ✅ Done |
| Access/refresh token session (`SessionManager` actor) | ✅ Done |
| Keychain service | ✅ Done |
| CI pipeline (build + test on every push/PR) | ✅ Done |
| Face ID / Touch ID (`BiometricAuthenticator`) |✅ Done|
| Unit tests | 🟡 In progress |
| Automatic app lock | 🟡 In progress |
| Step-up re-authentication (simple Face ID re-prompt, no HW signing) | ⬜ Not started |
| UI tests | ⬜ Not started |
| Threat model / security documentation | ⬜ Not started |
 
**Bonus / optional — beyond the stated scope, nice-to-have if time allows:**
 
| Area | Status |
|---|---|
| Secure Enclave / CryptoKit signing (local demo only) | ⬜ Optional |
| Security Center UI + activity log | ⬜ Optional |
 
---
 
## Getting started
 
```bash
git clone https://github.com/hamzaahmedsiddiqui/SecureVaultDemo-iOS.git
cd SecureVaultDemo
```
 
Create `SecureVaultDemo/Config/FirebaseConfig.swift` locally (it's git-ignored and generated from secrets in CI):
 
```swift
enum FirebaseConfig {
    static let apiKey = "<your-dev-api-key>"
    static let baseURLAccounts = "https://identitytoolkit.googleapis.com/v1/accounts"
}
```
 
Open `SecureVaultDemo.xcodeproj` in Xcode, select the `SecureVaultDemo` scheme, and run. 
