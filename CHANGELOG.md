# Changelog

## 0.2.0

- Depends on `@watchtowerobservability/react-native` `^0.6.0` (TV support, watch relay); peer ranges accept `react-native-tvos` (`0.88.2-0`).
- `uploadDsyms: true` (with `uploadSourceMaps`) in the plugin options: EAS builds upload their iOS dSYMs as well as the source maps (React Native SDK's `wt-rn-dsyms`, `WT_API_KEY` as an EAS secret).

## 0.1.0

- Config plugin `@watchtowerobservability/expo` (delegates to the React Native plugin; `key` defaults to `EXPO_PUBLIC_WT_KEY`).
- `init(overrides?)` reads `expoConfig.extra.watchtower`; release from `expo-application`, dist from `expo-updates`, channel, runtime version, device and OS tags; Expo Go detected and tagged `expo.go`.
- `ExpoRouterTracking` component and `useExpoRouterTracking`.
- `wt-expo-sourcemaps --from-eas-update update.json` uploads `eas update` source maps.
