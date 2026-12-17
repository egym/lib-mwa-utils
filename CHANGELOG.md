# @egym/mwa-utils

## 0.8.5

### Patch Changes

- Relax the `@capacitor/core` peer dependency range to allow 9.x releases and the `@ionic/portals` peer dependency range to allow 0.14.x releases.

## 0.8.4

### Patch Changes

- 036e0c4: Add publishOnboardingPushPermissionRejected() to notify the native app when push
  permission is rejected during onboarding, without sending a payload or timestamp.

## 0.8.1

### Patch Changes

- Relax the `@egym/mwa-logger` peer dependency range to allow the published 0.4.x releases.

## 0.8.0

### Minor Changes

- 5141809: Support Capacitor 4 through 8 and Ionic Portals 0.9 through 0.13 peers, publish
  explicit ESM and CommonJS entry points, and replace the Modern.js development
  toolchain. The legacy Ionic Portals 0.7 / Capacitor 4 fallback remains bundled
  temporarily for DLL's Android integration.

## 0.7.15

### Patch Changes

- Axios update

## 0.7.14

### Patch Changes

- Relax the `@egym/mwa-logger` peer dependency range to allow the published 0.3.x releases.

## 0.7.13

### Patch Changes

- Streamline command name across platforms

## 0.7.12

### Patch Changes

- Set repo url for publishing

## 0.7.11

### Patch Changes

- Node v24

## 0.7.10

### Patch Changes

- Another attempt at fixing publishing

## 0.7.9

### Patch Changes

- Use npm instead of modernjs for publishing

## 0.7.8

### Patch Changes

- [chore] Update publishing method

## 0.7.7

### Patch Changes

- Add publishNativeAppStartingRoute command

## 0.7.6

### Minor Changes

- Add openAppSettings command

## 0.7.4

### Patch Changes

- Add forceRefresh event

## 0.7.3

### Patch Changes

- allow all capacitor/core 7.x.x and ionic/portals 0.12.x versions

## 0.7.2

### Patch Changes

- Added the optional param `feature` to `trackEvent` command

## 0.7.1

### Patch Changes

- Fix refresh event

## 0.7.0

### Updated peer dependencies

- "@capacitor/core": "^7.0.0",
- "@ionic/portals": "0.12.0"

## 0.6.1

### Patch Changes

- UPD doc

## 0.6.0

### Minor Changes

- Add contentLoadingDidFinish event and remove instanceId param

## 0.5.2

### Patch Changes

- pass instanceId to getLinkingFlow

## 0.5.1

### Patch Changes

- expose getLinkingFlow

## 0.5.0

### Minor Changes

- New commands: setWidgetHeight, refresh, linking

## 0.4.1

### Patch Changes

- Releasing the 0.4.x version

## 0.4.0

### Minor Changes

- Adding BMA specific API to be re-used by the different MWAs

## 0.3.2

### Patch Changes

- reexport portals pub/sub api

## 0.3.1

### Patch Changes

- rm omit peer

## 0.3.0

### Minor Changes

- Add pub sub helpers

## 0.2.3

### Patch Changes

- Return full initial context response

## 0.2.2

### Patch Changes

- Add getPortalsInitialContext with fallback logic

## 0.2.1

### Patch Changes

- try another publish

## 0.2.0

### Minor Changes

- Add ionic-portals getInitialContext fallback logic

## 0.1.1

### Patch Changes

- init test modern
