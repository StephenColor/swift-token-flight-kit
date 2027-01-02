![TokenFlightKit](assets/banner.svg)

# TokenFlightKit

**Single-flight token refresh for iOS.** One actor owns the credential, the refresh
call and the keychain, so a hundred requests that collide on `401` produce exactly
**one** refresh — and all of them replay themselves with the new token.

Pure Swift · iOS 15+ · no dependencies · no SwiftUI · Swift 6 strict-concurrency clean

**[English](README.md) · [中文](README_ZH.md)**

---

## The bug it removes

```swift
if response.statusCode == 401 { try await refreshToken() }
```

A screen with eight parallel requests fails all eight at once; each one refreshes;
the server rotates the refresh token on every call; seven come back `invalid_grant`
and the user is signed out for no reason.

| Situation | TokenFlightKit |
|---|---|
| 100 requests get `401` in the same 50 ms | 1 refresh call, 100 successful replays |
| a `401` lands after the refresh finished | the cached new token, no second call |
| the just-minted token is rejected too | `refreshRejected` + one `onSessionExpire`, no loop |
| the app signs out mid-refresh | the late tokens are discarded and the store is cleared again |
| the caller that started the refresh is cancelled | the refresh continues for everyone else |
| the refresh throws | every waiter wakes with the same error; the logout hook fires once |

![The 401 storm, before and after](assets/01-storm.png)

## What is inside

**`TokenFlightCoordinator`** — an actor holding the cached token, the one in-flight
refresh and the credential store. Expiry-driven refreshes go through the same
single-flight path, so a cold launch with a stale token does not fan out either.

**`NetworkClient`** — async `RequestInterceptor` / `ResponseInterceptor` chains with
a `RequestContext` per attempt, idempotent coalescing (identical in-flight `GET`s
become one transport call), `401` → refresh → replay, and exponential backoff with
full jitter that obeys `Retry-After` in both its forms.

![The request pipeline](assets/05-pipeline.png)

**SPKI pinning** — `base64(SHA-256(subjectPublicKeyInfo))`, so renewing the same key
does not brick the app. The DER walker and SHA-256 are implemented inside the kit
(≈90 + 120 lines), checked against OpenSSL output and FIPS vectors, which keeps the
dependency list at Foundation / Security / os.

![SPKI pinning](assets/04-pinning.png)

**`KeychainCredentialStore`** — one generic-password item, subject to
`CredentialStore` and `KeychainEngine` protocols, with `InMemoryCredentialStore`
shipped for tests and previews.

## Quick start

```swift
import TokenFlightKit

let pins = PinningPolicy(pins: ["6Avo5XbwVyOc7QO/KuL9SoD6tIwu0uAQWiPJ+M8sQkY="])

let transport = URLSessionTransport(delegate: SPKIPinningDelegate(policy: pins))

let coordinator = TokenFlightCoordinator(
    store: KeychainCredentialStore(service: "com.example.app.credentials"),
    refresher: HTTPTokenRefresher.oauth(
        tokenURL: URL(string: "https://api.example.com/oauth/token")!,
        transport: transport
    ),
    configuration: .init(onSessionExpire: { expiry in
        await router.signOut(reason: expiry.reason)
    })
)

let client = NetworkClient(
    transport: transport,
    coordinator: coordinator,
    requestInterceptors: [BearerAuthInterceptor(coordinator: coordinator)]
)

let me = try await client.sendDecoding(.get(URL(string: "https://api.example.com/me")!), as: User.self)
```

## Apps with extensions — the multi-process boundary

The single-flight guarantee is **per process**. Sharing a Keychain access group
shares the stored item, not the flight — so an app, a widget and a notification
service extension that each build their own coordinator can each refresh and
rotate the refresh token on top of itself. TokenFlightKit 1.1.0 adds opt-in
cross-process coordination: an `flock` in the App Group container held across the
whole refresh cycle (never unlinked, released by the kernel if the holder dies),
a `generation` committed inside the same Keychain record as the tokens (a
sign-out tombstone rejects late writers), a Darwin notification plus a re-read
before next use, and an `.appExtension` role that never signs out — it reports
and asks the primary app to refresh. What no client can fix: if the server
already rotated the token and the response was lost or the process was killed,
only a server-side idempotency key or a short rotation grace window closes that
gap.

## Verified on real Apple tooling

The package ships with its test suite and is built on a Codemagic `mac_mini_m2` Mac
with `xcodebuild test` and `-strict-concurrency=complete -warnings-as-errors`. The
latest run (build `6b2b2e0129d47bc295eb296e`, commit `60c9ffc`) executed **127 tests
with 1 skipped, 0 failures and 0 Swift warnings / errors** on Xcode 27.2 against an
iOS Simulator. The skipped test is the simulator-keychain round trip that needs a
keychain entitlement the runner does not grant. The 100-concurrent-`401` storm runs
over a real `URLSession` (`URLProtocol` stub), cancellation races are covered, and
the 1.1.0 cross-process coordination is included. `XCTMetric` records the pipeline,
coalescer and refresh fan-out:

![XCTMetric results](assets/03-benchmarks.png)

## Requirements

* iOS 15.0+, Swift 5.9+, Xcode 15 or newer
* Zero third-party dependencies (`Foundation`, `Security`, `os`)
* No SwiftUI — the kit is view-layer agnostic

## Verified Tests & Fixed-Bug Log

- **Test suite — 127 XCTest cases: 126 passed, 1 skipped, 0 failing.** Codemagic `mac_mini_m2`, Xcode 27.2, iOS Simulator, build `6b2b2e0129d47bc295eb296e` (commit `60c9ffc`), strict concurrency + warnings as errors — 0 Swift warnings. The one skipped test is the simulator-Keychain round trip, which needs an entitlement the CI runner does not grant.
- **Real bugs found after the suite was green: 7** — concurrency · retry · packaging.
- **From the bug log (quoted from the audit record):**

> RetryPolicy did not clamp a negative maxDelay; a cancelled caller blocked for 2.02 s against a 0.2 s budget; ensureLoaded() flagged success before the store read returned; and .unsafeFlags in Package.swift broke every dependent build.

Counts match the [2026 archive](https://stephencolor.github.io/ios-flutter-2026-archive/) snapshot: 2,133 tests and 45 real bugs across the ten Swift/UIKit kits (December 2026 audit).

## Known Limitations / Out of Scope

- **This repository is the showcase, not the product.** It contains README, licence, diagrams and screenshots; the full Swift package source (26 library files), the 127-test XCTest suite (12 test files) and `Examples/TokenFlightDemo` ship in the paid ZIP. No `.swift` files live here.
- **Stack and requirements:** iOS 15.0+, Swift 5.9+, Xcode 15+; Foundation, Security and `os` only — no third-party dependencies, no SwiftUI, and no assumption about your view layer.
- **Single-flight is per process by default.** Sharing a Keychain access group shares the stored item, not the flight; opt in to `crossProcess` coordination (App Group `flock`, a generation record, a Darwin notification) for an app plus its extensions.
- **Some gaps only the server can close:** if the server already rotated the refresh token and the response was lost or the process was killed before committing, no client-side lock can recover it — that needs a server-side idempotency key or a short rotation grace window.
- **Not an OAuth login UI or an auth server:** you supply the token endpoint, the certificate pins for SPKI pinning and the `onSessionExpire` hook. The demo is built, installed and launched on the iOS Simulator in CI.

## Before You Buy (FAQ)

**What is in the ZIP, and can I try it before buying?**
The Gumroad ZIP carries the Swift package source (26 library files), the 127-test XCTest suite (12 test files), `Examples/TokenFlightDemo` (8 Swift sources, its own Xcode project), the English + Chinese README, `CHANGELOG.md` and the commercial licence. This repository shows the README, diagrams and screenshots — there is no source code here.

**What licence do I get, and can I use it in client work?**
Commercial licence, one-time purchase: use the software in unlimited applications you own, operate, or build as work-for-hire for a client; modification and closed-source distribution allowed. Reselling or redistributing the source is not allowed. Full terms: `LICENSE-COMMERCIAL.md`.

**What about refunds, payment methods and the bundle?**
30-day money-back guarantee — reply to your Gumroad receipt. Gumroad checkout accepts card payments; PayPal is not offered at checkout. Or get all ten Swift/UIKit kits for **$19.90** in the [Swift/UIKit 10-in-1 Bundle](https://stephencolor.gumroad.com/l/swift-uikit-10-in-1-bundle?utm_source=github&utm_medium=repo&utm_campaign=swift-token-flight-kit-bundle) (vs $29.00 individually · save $9.10 / 31% · 2,133 tests: 2,130 passed, 3 skipped, 0 failures, 0 warnings · 30-day refund).

## Licence and purchase

Commercial licence, one-time purchase: **$2.90** on
[Gumroad](https://stephencolor.gumroad.com/l/swift-token-flight-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-token-flight-kit) or **$15** on
[Codester](https://www.codester.com/items/78753/).

Full source, tests and docs are in the archive. See `LICENSE-COMMERCIAL.md`.
Not open source; redistribution of the source is not permitted.

## The series

Ten UIKit kits, same rules — pure Swift, no SwiftUI, no third-party dependencies, every number measured by `XCTMetric` on Codemagic `mac_mini_m2`, `$2.90` each on Gumroad, the first three also on Codester at `$15`:

| Kit | What it is | Buy |
| --- | --- | --- |
| **AsyncFeedKit** | Background CoreText layout, ImageIO downsampling and a single-flight decode pool for feeds that must not hitch. | [Gumroad](https://stephencolor.gumroad.com/l/swift-async-feed-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-token-flight-kit) · [Codester](https://www.codester.com/items/78752/) |
| **TokenFlightKit** *(this kit)* | One actor owns the token, the refresh flight and the keychain, so a hundred colliding `401`s cost one refresh. | [Gumroad](https://stephencolor.gumroad.com/l/swift-token-flight-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-token-flight-kit) · [Codester](https://www.codester.com/items/78753/) |
| **StreamTextKit** | Incremental TextKit 2 layout for token-by-token AI text: one block re-parsed, one write into the text storage. | [Gumroad](https://stephencolor.gumroad.com/l/swift-stream-text-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-token-flight-kit) · [Codester](https://www.codester.com/items/79097/) |
| **SyncQueueKit** | Offline-first write queue for iOS REST apps: WAL durability, idempotent replay, coalescing, backoff and 409 conflicts. | [Gumroad](https://stephencolor.gumroad.com/l/swift-sync-queue-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-token-flight-kit) |
| **VoiceSessionKit** | Real-time voice session engine for iOS: session state machine, barge-in policies, zero-allocation PCM ring buffer, vDSP spectrum, energy VAD and UIKit controls. | [Gumroad](https://stephencolor.gumroad.com/l/swift-voice-session-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-token-flight-kit) |
| **ResumableUploadKit** | Resumable uploads that survive the network and the app being killed: actor coordinator with stale-result rejection, streaming chunk SHA-256/MD5/CRC-32, adaptive part sizing, dual-slot crash-safe manifests and a UIKit progress center. | [Gumroad](https://stephencolor.gumroad.com/l/swift-resumable-upload-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-token-flight-kit) |
| **SheetPhysicsKit** | Physics-driven bottom sheets: closed-form spring, rubber band with exact inverse, UIScrollView-style projection and `snapBias`, generation-tokened state machine, nested-scroll arbiter, keyboard + intrinsic detents, Reduce Motion / VoiceOver and a pure-UIKit presentation layer. | [Gumroad](https://stephencolor.gumroad.com/l/swift-sheet-physics-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-token-flight-kit) |
| **AgendaGridKit** | Calendar timelines that survive DST, overlaps and real drags: explicit-Calendar time axis (23 h / 25 h days), overlap clusters with column-span expansion, all-day banners with `+N more`, O(log N + K) interval index, snapping policy, generation-tokened async commits with undo/redo, recycled accessible UIKit layer. | [Gumroad](https://stephencolor.gumroad.com/l/swift-agenda-grid-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-token-flight-kit) |
| **TileCropKit** | Big images, tiled: EXIF-aware pyramid with zoom hysteresis, rotated viewport SAT tile selection, actor decode pool with byte-bounded LRU and generation tokens, closed-form inscribed crop geometry, coalescing undo, strip-sampled PNG/JPEG/HEIC export and a pure-UIKit crop layer. | [Gumroad](https://stephencolor.gumroad.com/l/swift-tile-crop-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-token-flight-kit) |
| **BiometricLockKit** | Lock it like the system does: Face ID / Touch ID with enrolment-change detection, salted 150,000-round PBKDF2 PIN with constant-time compare, backoff that ignores clock changes, generation-tokened lock state, app-switcher privacy curtain and an accessible pure-UIKit lock screen (200 tests, 0 warnings). | [Gumroad](https://stephencolor.gumroad.com/l/swift-biometric-lock-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-token-flight-kit) |

> **Want all 10 kits?** Get the **[Swift/UIKit 10-in-1 Bundle — US$19.90](https://stephencolor.gumroad.com/l/swift-uikit-10-in-1-bundle?utm_source=github&utm_medium=repo&utm_campaign=swift-token-flight-kit-bundle)** (vs $29.00 individually · save $9.10 / 31% · 2,133 tests, 0 failures, 0 warnings · 30-day refund).
