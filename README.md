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

## Verified on real Apple tooling

The package ships with its test suite and is built on `macos-latest` with
`xcodebuild test -enableStrictConcurrency`-equivalent settings
(`-strict-concurrency=complete -warnings-as-errors`). The latest verified run,
[`47985595957`](https://github.com/StephenColor/swift-kits-ci/actions/runs/47985595957)
on Xcode 26.6 / Swift 6.3.3, executed **111 tests with 0 failures and 0 Swift
warnings** (one simulator-keychain round trip skips itself on a runner that grants
no keychain entitlement). The 100-concurrent-`401` storm runs over a real
`URLSession` (`URLProtocol` stub), cancellation races are covered, and `XCTMetric`
records the pipeline, coalescer and refresh fan-out:

![XCTMetric results](assets/03-benchmarks.png)

## Requirements

* iOS 15.0+, Swift 5.9+, Xcode 15 or newer
* Zero third-party dependencies (`Foundation`, `Security`, `os`)
* No SwiftUI — the kit is view-layer agnostic

## Licence and purchase

Commercial licence, one-time purchase: **$2.90** on
[Gumroad](https://stephencolor.gumroad.com/l/swift-token-flight-kit) or **$15** on
[Codester](https://www.codester.com/items/78753/).

Full source, tests and docs are in the archive. See `LICENSE-COMMERCIAL.md`.
Not open source; redistribution of the source is not permitted.

## The rest of the series

Three UIKit kits, same rules — pure Swift, no SwiftUI, no third-party dependencies, every number measured by `XCTMetric` on `macos-latest`, and `$2.90` each on Gumroad or `$15` on Codester:

| Kit | What it is | Buy |
| --- | --- | --- |
| **AsyncFeedKit** | Background CoreText layout, ImageIO downsampling and a single-flight decode pool for feeds that must not hitch. | [Gumroad](https://stephencolor.gumroad.com/l/swift-async-feed-kit) · [Codester](https://www.codester.com/items/78752/) |
| **TokenFlightKit** | One actor owns the token, the refresh flight and the keychain, so a hundred colliding `401`s cost one refresh. | [Gumroad](https://stephencolor.gumroad.com/l/swift-token-flight-kit) · [Codester](https://www.codester.com/items/78753/) |
| **StreamTextKit** | Incremental TextKit 2 layout for token-by-token AI text: one block re-parsed, one write into the text storage. | [Gumroad](https://stephencolor.gumroad.com/l/swift-stream-text-kit) · [Codester](https://www.codester.com/items/79097/) |
