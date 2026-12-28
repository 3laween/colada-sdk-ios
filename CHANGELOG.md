# Changelog

## 0.4.3 — 2026-12-28

- Maintenance release.

## 0.4.1 — 2026-12-21

- Attribution fixes.

## 0.4.0 — 2026-12-21

- `setExternalUserId(_:name:email:phoneNumber:)` accepts optional contact details.
- `ColadaUserInfo` accepts optional `userMetadata`.
- Attribution and stability improvements.

## 0.3.1 — 2026-12-17

- Fixes App Store upload error ITMS-90208 with Swift Package Manager
  ([#2](https://github.com/3laween/colada-sdk-ios/issues/2)). Remove any build step that
  deletes `Colada.framework` before upgrading.
- The privacy manifest is included with CocoaPods too.

## 0.3.0 — 2026-11-24

- Optional `eventId` on `reportEvent` and `reportRegistration`.

## 0.2.7 — 2026-09-28

- Maintenance release.

## 0.2.1 — 2026-08-24

- Deep link attribution fixes.

## 0.2.0 — 2026-08-19

- **Breaking:** removed `identifyUser(email:phone:)` and `AttributionEventMetadata.phoneNumber`.
  Use `setExternalUserId(_:)`.
- **Breaking:** removed `requestTrackingPermission()`, `idfa` and `ColadaTrackingStatus`. If
  your app's privacy manifest lists a Colada domain as a tracking domain, remove it.
- **Breaking:** `configure(apiKey:)` is now `async throws`.
- Added `ColadaClipboard` and `ColadaSKAdNetwork`.
- `reset()` fixes.

## 0.1.1 — 2026-08-15

- First public release.
