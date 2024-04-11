  - Goal for `0.1.0`: **Make zap.store a viable replacement for Obtainium (for the average nostrich)**
  - Goal for `0.2.0`: **Allow users to log in and zap apps**

## 0.1.0

### Discoverability

Focus: Android only.

At this time, virtually no developers have signed any of their releases with their nostr key.

In order to bootstrap with a decent set of apps nostriches are familiar with, we are introducing curation (only from the zap.store keypair (ZSK) for now). The plan is to start off purely reliant on our middleman reputation and actively phase it out in favor of verification.

A server process will be polling for latest releases of a series of predefined Github repositories (20? 30?) of developers active on nostr. It will parse APKs and continually produce and sign apps, releases and metadata (see Appendix A) with the ZSK. All events and artifacts will be published to `relay.zap.store` which acts both as a relay and a Blossom server.

With enough data, the UI can offer a search feature (only via `relay.zap.store` as it supports NIP-50) in the search screen. Search results will show apps having at least one kind 1063 with a MIME type of `application/vnd.android.package-archive` and suitable for the device architecture.

### Security

Sources like `url` or `repository` (e.g. `https://github.com/zapstore/zapstore`) will be shown in the release detail card to add to the source reputation.

All apps, releases and metadata will initially be signed by ZSK so a label "hand picked by zap.store" or similar is appropriate, as well as  another one showing whether the app has been signed by the developer or not. If it has not, add instructions to "poke" the dev and send them to a developer landing page with more information. This will have to rely on copy-pasting as no messages can be sent from the app right now.

Web of trust indicators will be limited to "X people I follow, follow the developer", provided by the `wot-dvm` which for now is just an API running at `https://zap.store/wot`.

Where appropriate, the user will be able to install or update any app, including zap.store itself. There is a screen with a list of installed apps that can be updated, which will include dev-signed apps previously installed on the device (excluding those signed by F-Droid and Google Play), making zap.store an Obtainium drop-in replacement.

Upon user installation/update request, zap.store will check for file integrity and, if available, a NIP-69 check (see Appendix B). Reminder that on Android the most important installation is the first one because it is based on Trust On First Use, however, NIP-69 checks on updates are still important - they could detect previously installed malware.

### Website

There will be a landing page for developers at `https://zap.store/developers` where different options will be offered in order for them to verify their apps on zap.store:
 - signing up for DM reminders of "hey you just made a release, sign your app/release/metadata" by visiting this website or using this CLI tool (active)
 - if using Github, integrate a Github action that takes either an nsec or connects to a bunker with an auth token (set and forget)
 - sign a NIP-69 linking their PGP key or APK certificate (set and forget), used in combination with the delegation tags (`p`/`zap`)

The main page at `https://zap.store` will have a download APK link and instructions to manually verify it with open source tools.

## 0.2.0

### User actions

Enable logging in via Amber app - which ideally can already be obtained on zap.store.

This gives us zaps, NIP-32 recommendations and tagging/DMing developers. UX wise the right moment to ask for a zap (or a review, or a more explicit trust attestation) is when the user taps on Update.

### Developers

Zaps will encourage devs to sign their apps, also offer some kind of badge for early birds (gamification)

### Updates

DVMs: Make WoT API a DVM and work on updating kind 3s, maybe offer malware scanning as DVM

Decentralization: Look for pool library or support multiple websocket connections, ask more people to run bun-relay as `relay.zap.store` replicas, enable configuring relays in UI

## Appendix A - Models and relationships

zap.store is mainly concerned with the following models:
 - `FileMetadata` (metadata) (NIP-94, kind 1063)
 - `ReleaseArtifactSet` (release) (NIP-51, kind 30063)
 - `Application` (app) (NIP-XX, kind 32267)

![uml](https://github.com/zapstore/zapstore/assets/126621043/b6610e8d-582a-48ee-8515-f03678f5c065)

### `FileMetadata`

```jsonc
{
  "id": "fb21779c6bf2a4bd2cb2c624dde33f0cef5a387b7d7e281925f4926a936db1b6",
  "pubkey": "df173277182f3155d37b330211ba1de4a81500c02d195e964f91be774ec96708",
  "sig": "26c3fe8c3efebf0...d64",
  "kind": 1063,
  "created_at": 1708699082,
  // Name and version will be picked up from app & release,
  // content here is descriptive and may be used as fallback
  "content": "Mutiny Wallet 0.5.9",
  "tags": [
    // One or more URLs to this file
    ["url", "https://relay.zap.store/e97907c2066e712de8c71dc75a0553fcd7420e16a01c6204c4dd034a39ab8032.apk"],
    ["url", "https://github.com/MutinyWallet/mutiny-web/...v0.5.9.apk"],
    // SHA-256 hash
    ["x", "e97907c2066e712de8c71dc75a0553fcd7420e16a01c6204c4dd034a39ab8032"],
    // mime type
    ["m", "application/vnd.android.package-archive"],
    // Size
    ["size", "25312997"],
    // One or more system architectures
    ["arch", "arm64-v8a"],
    ["arch", "armeabi-v7a"],
    ["arch", "x86"],
    ["arch", "x86_64"],
    // Source repository from where this artifact was derived
    // (value can also be a pointer to a NIP-34 kind 30617 repository: 30617:<base-repo-owner-pubkey>:<base-repo-id>)
    ["repository", "https://github.com/MutinyWallet/mutiny-web"],
    // Icon URL (can also use `thumb`)
    ["image", "https://relay.zap.store/b330211ba1de4a81500c02d195e964f91.jpg"],
    // Optional, ONE p + ONE zap will be understood as "authorship delegation" from `pubkey` to `p`
    ["p", "df173277182f3155d37b330211ba1de4a81500c02d195e964f91be774ec96708"],
    ["zap", "df173277182f3155d37b330211ba1de4a81500c02d195e964f91be774ec96708", "wss://relay.zap.store", "1"],
    // Not recommended, but a fallback to find an app if a parent 30063 isn't published
    ["a", "32267:5fbf8534f5516aedc7f545ce2add26fd055661ba042ac1227f4b4dc9f45a3d94:com.mutinywallet.mutinywallet"]
  ]
}
```

#### sources for event creation

From APK contents: `content`, `url`, `x`, `m`, `size`, `arch`, `image`, `thumb`

From arguments to fetcher: `repository`, `p`, `zap`

## `ReleaseArtifactSet`

```jsonc
{
  // Release notes in markdown
  "content": "### Awesome release!",
  "created_at": 1708699311,
  "id": "add26fd055661ba042ac1227f4b4dc9f45a35fbf8534f5516aedc7f545ce2d94",
  "kind": 30063,
  "pubkey": "df173277182f3155d37b330211ba1de4a81500c02d195e964f91be774ec96708",
  "sig": "45955ea...2b3dff898da509dfef371e15b8e8037408ddf5",
  "tags": [
    // App identifier @ version
    ["d", "com.mutinywallet.mutinywallet@0.5.9"],
    // Fallback for release notes in case content is empty
    ["url", "https://github.com/MutinyWallet/mutiny-web/releases/tag/v0.5.9"],
    // One or more references to files
    ["e", "fb21779c6bf2a4bd2cb2c624dde33f0cef5a387b7d7e281925f4926a936db1b6"],
    // Reference to app
    ["a", "32267:5fbf8534f5516aedc7f545ce2add26fd055661ba042ac1227f4b4dc9f45a3d94:com.mutinywallet.mutinywallet"]
  ]
}
```

#### sources for event creation

From APK contents: app identifier and version for `d`

From github: `content`, `url`

## `Application`

```jsonc
{
  // Project description (README.md)
  "content": "### Running Mutiny Web\n### Dependencies...",
  "created_at": 1708699444,
  "id": "5fbf8534f5516aedc7f545ce2add26fd055661ba042ac1227f4b4dc9f45a3d94",
  "kind": 32267,
  "pubkey": "df173277182f3155d37b330211ba1de4a81500c02d195e964f91be774ec96708",
  "sig": "45955ea...2b3dff898da509dfef371e15b8e8037408ddf5",
  "tags": [
    // Reference
    ["d", "com.mutinywallet.mutinywallet"],
    // App name (fallback, first heading on README.md)
    ["name", "Mutiny Wallet"],
    // Short app description (About on github)
    ["description", "The frontend for Mutiny Wallet"],
    // Icon URL
    ["icon", "https://relay.zap.store/b330211ba1de4a81500c02d195e964f91.jpg"],
    // One or more images (typically for screenshots, can be videos too)
    ["image", "https://relay.zap.store/4a81500c02d195e964f91b330211ba1de.jpg"],
    ["image", "https://relay.zap.store/c02d195e964f91b330211ba1de4a81500.jpg"],
    // Cover image
    ["cover", "https://relay.zap.store/e964f91b330211ba1de4a81500c02d195.jpg"],
    // Source repository from where this artifact was derived
    // (value can also be a pointer to a NIP-34 kind 30617 repository: 30617:<base-repo-owner-pubkey>:<base-repo-id>)
    ["repository", "https://github.com/MutinyWallet/mutiny-web"],
    // Optional, ONE p + ONE zap will be understood as "authorship delegation" from `pubkey` to `p`
    ["p", "df173277182f3155d37b330211ba1de4a81500c02d195e964f91be774ec96708"],
    ["zap", "df173277182f3155d37b330211ba1de4a81500c02d195e964f91be774ec96708", "wss://relay.zap.store", "1"]
  ]
}
```

#### sources for event creation

From APK contents: `d`, `icon`

From github: `description`, `content`

From arguments to fetcher: `name`, `image`, `cover`, `repository`, `p`, `zap`

## Appendix B - NIP-69: Linked Crytographic Identities

This is a NIP I'm writing up that inter-links a nostr identity with a PGP or certificate identity.