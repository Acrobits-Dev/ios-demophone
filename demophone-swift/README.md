# Swift Demophone — SDK 26.0.2

This document describes the Swift demo changes for upgrading from SDK 25.3.38 to 26.0.2. It covers the package configuration and API adaptations in this project.

## Package dependency

The `SwiftPhone` target now uses `SoftphoneSwiftPackage-saas`, pinned to **26.0.2**, in place of `SoftphoneSwiftPackage-saas-video`.

- Repository: `https://github.com/acrobits/SoftphoneSwiftPackage-saas.git`
- Package product: `SoftphoneSwiftPackage-saas`
- Version requirement: exact version `26.0.2`
- Resolved revision: `952be9c4b33d439ddfc07773959d51761bbafdf4`

Both [project.pbxproj](SwiftPhone.xcodeproj/project.pbxproj) and [Package.resolved](SwiftPhone.xcodeproj/project.xcworkspace/xcshareddata/swiftpm/Package.resolved) reflect this change. The SIPIS provider dependency remains at `1.0.238217`.

Video-specific source code is guarded by `#if VIDEO_FEATURE`. The current Debug configuration defines `VIDEO_FEATURES` (plural), which does not enable those blocks; Release does not define `VIDEO_FEATURE`. Enable `VIDEO_FEATURE` only when using an SDK package that provides the required video APIs.

## Audio routing

The audio routing changes are in [AppDelegate.swift](SwiftPhone/AppDelegate.swift).

`getCallAudioRoute()` now returns a route object. Speaker detection reads its `type` and compares it with `CurrentAudioRoute_Speaker`, replacing the direct comparison with `AudioRoute_Speaker`.

Route selection now uses `SoftphonePreferredAudioRoute`:

```swift
if let audioRoute = SoftphoneBridge.instance().audio()?.getCallAudioRoute() {
    let newSpeaker = audioRoute.type != CurrentAudioRoute_Speaker
    SoftphoneBridge.instance().audio()?.setCallAudioRoute(
        route: newSpeaker
            ? SoftphonePreferredAudioRoute.speaker()
            : SoftphonePreferredAudioRoute.default()
    )
}
```

Turning the speaker off requests the default route, replacing the previous explicit `AudioRoute_Receiver` selection. The demo refreshes its call views after requesting a route change.

The observer callback also changes from:

```swift
func onAudioRouteChanged(_ route: AudioRouteType)
```

to:

```swift
func onAudioRouteChanged()
```

The callback continues to refresh the call views. Read the current route through `getCallAudioRoute()` when route details are needed.

## SDK termination

`stopSoftphoneSdk(_:)` now requests termination through the completion-based API:

```swift
SoftphoneBridge.instance().state()?.requestTermination(within: 20) { [weak self] in
    guard let self = self else { return }
    // Update SDK state and invoke pending completion callbacks.
}
```

This replaces `terminate()` followed by a repeating timer polling `isTerminated()`. The demo passes a termination interval of 20 seconds. In the completion handler it sets `sdkState` to `.stopped`, clears any termination timer, invokes the pending termination callbacks, and empties the callback list.

## Verification

Open `SwiftPhone.xcodeproj`, resolve the Swift packages, and build the `SwiftPhone` scheme. Confirm that the resolved SDK version is `26.0.2`.

When testing on a device or simulator with a configured SIP account:

1. Start a call and toggle the speaker on and off; confirm the route and call controls update.
2. Change the audio route externally and confirm the call UI refreshes.
3. Stop the SDK and confirm the UI reaches the stopped state when termination completes.
4. Start the SDK again and confirm account registration and calling still work.
