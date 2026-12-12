---
name: unity-iap
description: "Unity IAP 5: StoreController setup, catalog, stores, receipts, restore, testing, migrating."
requires:
  unity: ">=6000.0"
packages:
  com.unity.purchasing: ">=5.4.0"
tools: [packages, docs, settings]
---

# Unity In-App Purchasing (IAP 5)

## When this applies

The user wants to sell consumables, non-consumables or subscriptions through the App Store or Google Play, or to
move an existing purchase integration (IAP 4, RevenueCat, Adapty, native billing) to Unity IAP. Package guidance
goes stale fast: before writing code, read the current pages with `unity_docs` (`url`, the Docs list below).

Check what is there: `list_packages` with `name:"purchasing"`, then `search_packages` `query:"com.unity.purchasing"`
for the version Package Manager recommends. This guide was checked against **IAP 5.4.4** (October 2026). IAP 5
requires Unity 2022.3 or later, so every Unity 6 Editor qualifies. `grep` the scripts for `IStoreListener`,
`IDetailedStoreListener`, `UnityPurchasing.Initialize` and `ConfigurationBuilder`: any hit is IAP 4 code.

Decisions to make with the user:

- **Catalog source.** The **Remote Catalog** (Unity Dashboard, needs a linked cloud project and a signed-in player,
  editable without a new build; required for Direct-to-Consumer payments), a **code catalog** (`CatalogProvider`),
  or an existing **IAP Catalog window** catalog (`IAPProductCatalog.json`). From 5.4.4 the IAP Catalog window and
  Codeless IAP menus exist only in projects that already have a local catalog.
- **Product types.** Consumable (can be bought again, never restored: the game tracks what was granted),
  Non-Consumable (owned once, restorable), Subscription.
- **Validation.** On-device or server-side (below). Server-side is recommended for anything a server grants.

## Steps

1. **Install.** `add_package` `identifier:"com.unity.purchasing"` (or pin the version `search_packages` returned),
   as the last call of its own plan step; Unity reloads scripts afterwards.
2. **Project setup (the user does these in the Editor):** **Edit > Project Settings > Services** (General Settings)
   to link a cloud project (needed for the Remote Catalog, Google license key and reporting); **Edit > Project
   Settings > Services > In-App Purchasing** to enable IAP; for Google Play, paste the license key from Play
   Console > Monetization setup, then **Push License Key to Cloud** and, for local validation, **Obfuscate
   License Key** (generates `GooglePlayTangle.cs`). From 5.4.4 an Android build warns while the key or the cloud
   link is missing.
3. **Startup script** (one `MonoBehaviour` in the first scene, kept alive with `DontDestroyOnLoad`):
   - get the controller: `var store = UnityIAPServices.StoreController();`
   - subscribe **before** connecting: `OnPurchasePending`, `OnPurchaseConfirmed`, `OnPurchaseFailed`,
     `OnProductsFetched`, `OnProductsFetchFailed`, `OnPurchasesFetched`, `OnStoreDisconnected`;
   - `await store.Connect();` (in `Start`, not `Awake`);
   - fetch products: `store.FetchProducts(list of ProductDefinition)`, or a `CatalogProvider` /
     `RemoteCatalogProvider` passing `store.FetchProductsWithNoRetries` (not `FetchProducts`, which won't convert);
   - in `OnProductsFetched`, call `store.FetchPurchases()` to get owned purchases and unfinished orders.
   - With the Remote Catalog, initialize UGS and sign the player in first (`UnityServices.InitializeAsync`,
     Authentication). Unity warns that an anonymous player loses purchase history on reinstall.
4. **Buy and grant.** `store.PurchaseProduct(productId)`. In `OnPurchasePending(PendingOrder order)`: validate,
   grant the content, then `store.ConfirmPurchase(order)`. `OnPurchaseConfirmed` delivers a `ConfirmedOrder` or a
   `FailedOrder`: check the type. Keep the `PendingOrder` to retry; an unconfirmed order comes back through
   `OnPurchasePending` at the next start, so granting must be idempotent (key it on the transaction ID).
5. **Restore.** Google Play restores owned products on the first `FetchPurchases()` after a reinstall. Apple
   **requires** a Restore Purchases button that calls `store.RestoreTransactions((ok, error) => ...)`; restored
   purchases then arrive through `OnPurchasesFetched`. Ownership comes from `Orders.ConfirmedOrders`, or
   `CheckEntitlement(product)` for one product; `Product.hasReceipt` has no direct replacement.
6. **Receipts.**
   - Apple (StoreKit 2) validates transactions on the device itself. For a server, send
     `order.Info.Apple.jwsRepresentation` to the App Store Server API; it is null on a StoreKit 1 device.
   - Google: send the receipt `Payload` (from `order.Info.Receipt`) to your server; local checks use
     `CrossPlatformValidator` with `GooglePlayTangle`. Unity IAP has no hosted validation service.
7. **Platform settings.** `get_project_settings` `section:"player"` with `target:"Android"` or `"iOS"` shows
   `applicationIdentifier`, which must match the Play Console / App Store Connect app. StoreKit 2 needs iOS 15 or
   later (`ios.targetOSVersion`); from IAP 5.1 older devices fall back to StoreKit 1. Change a key with
   `set_project_settings` only when the user asks.

## Testing

- **In the Editor** the Fake Store stands in for the real store: purchases succeed or fail without a device. It
  tests your flow, not store configuration.
- **On devices** (store-side, outside AI Familiar): on Google Play, add license testers in Play Console; they get
  test payment instruments and can sideload a build whose package name matches the Play app (a testing track is for
  wider QA, and non-tester purchases there are real charges). Apple uses Sandbox testers from App Store Connect.
  Product IDs must match the store exactly.
- `get_console` after a Play-mode run shows the IAP warnings, for example a handler attached after a call that needed it.

## Migrating

- **From IAP 4:** `UnityPurchasing.Initialize` becomes `Connect` + `FetchProducts` + `FetchPurchases`;
  `ProcessPurchase` becomes `OnPurchasePending` (new) plus `OnPurchasesFetched` (restored); `IStoreController`
  becomes `StoreController`; `ConfirmPendingPurchase` becomes `ConfirmPurchase(PendingOrder)`; store extensions
  become extended services (null on unsupported platforms, so check); `SubscriptionManager` is obsolete
  (use `order.Info.PurchasedProductInfo[n].subscriptionInfo`, PascalCase methods such as `IsSubscribed()`);
  developer payloads are gone. IAP 5 drops UWP, the Amazon Appstore and the Unity Distribution Portal.
- **From RevenueCat or Adapty:** keep the store product IDs; recreate them as catalog listings. Only one library may
  finish (acknowledge or confirm) a transaction. To keep the other SDK for analytics or entitlements while Unity IAP
  buys, put it in its "your app completes purchases" mode (RevenueCat calls this `PurchasesAreCompletedBy` MyApp,
  formerly observer mode; check the vendor's current docs) and give it StoreKit 2 data:
  Unity's upgrade guide warns third-party SDKs that expect the StoreKit 1 app receipt silently stop receiving iOS
  purchases. Re-point any server-to-server store notifications, and make one test purchase per platform to confirm
  the SDK still reports it. Remove the old SDK's purchase code before shipping.
- **From native billing** (Google Play Billing Library, StoreKit 2): IAP 5.4 wraps Billing Library 9.0.0 and
  StoreKit 2, so remove the project's own billing plugin and its dependency to avoid two billing clients. Map:
  acknowledge or consume becomes `ConfirmPurchase`; querying purchases becomes `FetchPurchases`; StoreKit
  `Transaction.currentEntitlements` becomes `OnPurchasesFetched`; Google subscription upgrades use
  `GooglePlayStoreExtendedPurchaseService.UpgradeDowngradeSubscription` with a `GooglePlayReplacementMode`.

## Verify and pitfalls

- `list_packages` shows `com.unity.purchasing` 5.x, `get_console` is clean after the recompile, and the Fake Store
  flow grants and confirms each product once.
- **Never grant twice:** grant in `OnPurchasePending` only after validation, then confirm. An order left unconfirmed
  returns every launch, and Google Play refunds a purchase not acknowledged within three days.
- **Offline restore on Google Play** can omit owned purchases (a console warning only): don't revoke entitlements
  because `OnPurchasesFetched` came back empty.
- IAP 5.4 processes Developer Data, so the game manages consent through the `UnityConsent` module.
- D2C payments (Stripe, Coda) and webshops need the Remote Catalog and Unity Authentication; they are out of
  this guide's scope (read the IAP docs index).

## Docs

`unity_docs` (the `docs` family) reads these with `url`; the IAP manual lives on docs.unity.com, the API on the
package docs pinned to 5.4.

- [IAP docs index (llms.txt)](https://docs.unity.com/en-us/iap/llms.txt)
- [Set up and initialize IAP](https://docs.unity.com/en-us/iap/set-up-in-app-purchasing.md)
- [Upgrade from IAP v4 to v5](https://docs.unity.com/en-us/iap/upgrade-to-iap-v5.md)
- [Catalogs and catalog listings](https://docs.unity.com/en-us/iap/catalogs-and-catalog-listings.md)
- [Purchases](https://docs.unity.com/en-us/iap/purchases.md)
- [Receipt validation](https://docs.unity.com/en-us/iap/receipt-validation.md)
- [Restore purchases](https://docs.unity.com/en-us/iap/restore-purchases.md)
- [Stores (Fake Store)](https://docs.unity.com/en-us/iap/stores.md)
- [Add a Google license key](https://docs.unity.com/en-us/iap/add-a-google-license-key-to-your-project.md)
- [StoreController API (5.4)](https://docs.unity3d.com/Packages/com.unity.purchasing@5.4/api/UnityEngine.Purchasing.StoreController.html)
- [UnityIAPServices API (5.4)](https://docs.unity3d.com/Packages/com.unity.purchasing@5.4/api/UnityEngine.Purchasing.UnityIAPServices.html)
- [IAppleOrderInfo API (5.4)](https://docs.unity3d.com/Packages/com.unity.purchasing@5.4/api/UnityEngine.Purchasing.IAppleOrderInfo.html)
- [IAP changelog (5.4)](https://docs.unity3d.com/Packages/com.unity.purchasing@5.4/changelog/CHANGELOG.html)
