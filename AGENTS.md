# How To Make Timed Random Number

HarmonyOS smart watch codelab: a single screen shows a 6-digit number and a `ScaleRing` progress with 30 ticks; a one-second `setInterval` advances the ring and generates a new number every 30 seconds, like an authenticator code. The number is derived from `Date.now()` with fixed arithmetic in `generateSixDigitNumber`; it is a UI demo, not a TOTP implementation and not secure. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page |
| SDK | Compatible HarmonyOS 5.1.0(18) (`build-profile.json5`, no `targetSdkVersion` set); hvigor model 5.1.0 |
| Kits | ArkUI only for the sample logic |
| Permissions | None |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Whole sample: `generateSixDigitNumber`, 30-second cycle in `aboutToAppear`, `clearInterval` in `aboutToDisappear`, `Progress` ring and the number |

## Notes for changes

- The 30-second cycle counts from when the page appears, not from wall-clock 30-second windows. Real OTP codes (RFC 6238) need a shared secret, HMAC (Crypto Architecture Kit) and `floor(unixTime / 30)` as the counter.
- `watchSize` fixes the layout to 466 px; use percentages if you target other watch sizes.
- Keep the `clearInterval` in `aboutToDisappear` when you change the timer.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
