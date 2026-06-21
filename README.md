# PosturePods — Privacy Policy

**Effective date:** June 21, 2026

PosturePods (also referred to as *JarvisDataTracker*) is a **personal, non-commercial iOS
app developed and used solely by its developer**. This privacy policy is published to satisfy the
WHOOP API application requirement and to make clear, unambiguously, how the app handles data.

## This app has exactly one user

PosturePods is a private personal project. It is **not distributed, sold, offered, or made available
to anyone else**, and it is **not used by any person other than its developer**. There are no user
accounts, no sign-up, and no second user. It will never be published to the App Store or shared with
other people.

## What data the app accesses

- **WHOOP data** — only after the developer explicitly authorizes it via WHOOP's official OAuth flow,
  and only with the scopes `read:recovery`, `read:sleep`, and `offline`. This includes recovery score,
  heart-rate variability (HRV), resting heart rate, and sleep performance/duration.
- **Device motion** — AirPods and iPhone motion sensors, used on-device to estimate head posture,
  focus, and activity.
- The developer's own subjective check-ins entered manually.

## How the data is used

All data is used **only on the developer's own device**, to display the developer's personal state
(posture, focus, fatigue) and history. The data is not used for advertising, profiling for others,
research on others, or any commercial purpose.

## Storage

- All app data is stored **locally on the device** (Apple SwiftData) and never leaves it except as
  described below.
- WHOOP API **credentials and tokens are stored in the iOS Keychain** on the device.
- There is **no backend server, no cloud database, and no hosting operated by the developer.**

## Sharing and transmission

- Data is **never sold, rented, shared with third parties, or uploaded** to any server operated by
  the developer or anyone else.
- The **only** network communication is directly between the app and **WHOOP's official API**, to
  fetch the developer's own WHOOP data using the developer's own credentials.
- The developer may manually export their own data (JSON/CSV) via the iOS share sheet; any such export
  is initiated and controlled entirely by the developer.

## Retention and deletion

- The developer can delete all stored data from within the app at any time, and uninstalling the app
  removes all of it.
- WHOOP access can be revoked at any time by disconnecting within the app, or from the developer's
  WHOOP account settings.

## Analytics and tracking

The app contains **no analytics, no advertising, no tracking, and no third-party SDKs.**

## Children

The app is not directed at children; its sole user is the adult developer.

## Changes

This policy may be updated; the effective date above will be revised accordingly.

## Contact

For any questions about this policy, contact the developer via their GitHub profile:
<https://github.com/rohanaryagondi>.
