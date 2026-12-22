# Transportation Smart Wearable

Smart watch public transit app built on İzmir Metropolitan Municipality bus data. After Huawei ID sign-in, a menu opens balance top-up with In-App Purchase (consumables `50tl`, `100tl`, `200tl`), QR payment (an ArkUI `QRCode` with a random payment ID) and NFC payment through host card emulation with a simulated POS result and sounds, bus search by line number from the CKAN open data API, announcements, and a map of nearby stops with approaching buses and remaining stop counts. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

|  |  |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with one global `NavPathStack` (`NavigationManager`) |
| SDK | HarmonyOS 6.0.1(21) target, 6.0.0(20) compatible (`build-profile.json5`); hvigor model 6.0.1 |
| Modules | `entry` (app) and `core` (shared HSP, `"type": "shared"`, exported through `core/Index.ets`, dependency `core: file:../core`) |
| Kits | IAP Kit, Account Kit, Map Kit, Location Kit, Connectivity Kit (`cardEmulation`, `nfcController`), Network Kit (`http`), Crypto Architecture Kit, Media Kit and Audio Kit (payment sounds), Notification Kit, ArkData (preferences, relational store) |
| Permissions | `ohos.permission.NFC_CARD_EMULATION`, `NFC_TAG`, `INTERNET`, `APPROXIMATELY_LOCATION`, `LOCATION` |
| NFC | `EntryAbility` declares the action `ohos.nfc.cardemulation.action.HOST_APDU_SERVICE` and four `payment-aid` metadata entries |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| entry/src/main/ets/pages/Index.ets | `Navigation` host and route builder (`NavigationConstants` names) |
| entry/src/main/ets/pages/login/ | Huawei ID sign-in |
| entry/src/main/ets/pages/balance/ | Product list and purchase flow through `IapManager` |
| entry/src/main/ets/pages/qr/ | Payment home, QR pay, NFC pay and result pages with view models |
| entry/src/main/ets/pages/search/, service/searchPageService/ | Line search over CKAN datasets (`EshotService`, `ApiManager`) |
| entry/src/main/ets/pages/map/ | Map, nearby stops, approaching buses |
| entry/src/main/ets/pages/announcements/ | Announcements from a CKAN datastore resource |
| entry/src/main/ets/service/TransportationService.ets | İzmir bus API calls through `HttpManager` |
| entry/src/main/ets/common/IapProductConstants.ets | IAP product IDs |
| entry/src/main/resources/rawfile/ | `BusInformation.json`, `BusMoveTime.json`, stop icon, payment sounds |
| core/src/main/ets/ | Shared managers: `iap/`, `hce/`, `map/`, `network/HttpManager.ets`, `storage/`, `notification/`, `permission/`, `theme/`, `logger/` |

## Before it runs

- API base URLs are empty: `setBaseUrl('')` in `service/TransportationService.ets` and `baseUrl = ''` in `service/searchPageService/EshotService.ets`. Set them to the İzmir open data hosts the endpoints belong to (`/api/iztek/...`, `/api/ibb/cbs/...` and the CKAN `datastore_search` endpoint), or search, map and announcements return nothing.
- `module.json5` ability metadata `client_id` is the AppGallery Connect client ID of the original project. Replace it with your own, keep `bundleName` in `AppScope/app.json5` equal to your AppGallery Connect app, and register the signing fingerprint there for Account Kit and Map Kit.
- In-App Purchase needs the products `50tl`, `100tl`, `200tl` created as consumables in AppGallery Connect and an IAP sandbox account for testing.
- NFC payment needs a watch with NFC and HCE; the POS outcome is simulated in `HceUtils._simulatePosRead`.

## Gotchas

- `LoginViewModel` catches sign-in errors with `if (isEmulator() || true)` and navigates home anyway, so a failed Huawei ID sign-in still logs in.
- `HttpManager.buildUrl` appends a stray `}` when an endpoint has no leading `/` and inserts `?/` before query parameters; current endpoints pass full query strings and start with `/`.

## Build and run

1. Open the repository root in DevEco Studio 6.0 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a Huawei watch or the wearable emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
