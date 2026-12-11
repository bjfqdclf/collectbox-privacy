# FanBox Privacy Policy

**Effective date: November 29, 2026**

FanBox ("the app") is developed and maintained by independent developer Anhua Lei. This policy explains how the app handles your information. **In short: the developer collects no personal data, and your collection records live only on your device and in your own iCloud. "Import from screenshots" is an optional feature that you must configure yourself with a third-party model provider; once enabled, the app sends the screenshot images you select directly to the provider you choose (see section 4).**

## 1. Data we do not collect

The app has no user accounts, registration, or login (your iCloud account is managed by the system, not by the app). We therefore do not collect:

- Identity information such as name, email, or phone number
- Location data
- Contacts, photo metadata, or device identifiers
- Usage analytics or crash statistics (no analytics or advertising SDKs are integrated)
- Any tracking data (no cookies, no cross-app tracking)

## 2. Where your collection data lives

Records you create (names, prices, purchase dates, channels, photos, preorder and balance information, notes) are stored only:

1. **On your device**, in the app's local database;
2. **In your own iCloud space**, when sync is enabled, via Apple CloudKit's **private database**, syncing across your devices.

Data in a CloudKit private database is accessible **only by you** through your Apple account. **The developer cannot read, access, or back up any of your collection data.**

## 3. Backup file import and export

Exporting and importing **backup files** happens entirely on your device: you choose where exported files go and which files to import. Nothing passes through any server; the developer neither participates in nor can obtain these files.

("Import from screenshots" is a separate feature that does involve network transmission — see section 4.)

## 4. Import from screenshots (optional, requires your own setup)

The app can import products from screenshots: you pick screenshots of a product page from a shopping app, a **multimodal large language model** recognizes the product name, price, variants and other details, and the app pre-fills the edit form for you to review before saving.

**There is no on-device fallback for this feature.** You must configure it yourself before it can be used: it lives under Settings → Personalization → AI Recognition, is **off by default**, and requires you to enter your own API key for a third-party model provider (for example Zhipu GLM-4V, Tongyi Qianwen VL, Kimi Vision, or a compatible service you configure yourself).

When you enable and use this feature:

- **What is sent:** **the screenshot images you select**. Before uploading, the app downsamples and compresses them (long edge no larger than about 1280 pixels) to save bandwidth and cost, **but the image content is not cropped or masked**.
- **⚠️ Important:** **everything visible** in a screenshot is sent along with the image. Besides product names and prices, this may include **shipping addresses, store names, account nicknames, order details** or anything else appearing in the screenshot. **Please check the contents before selecting a screenshot, and crop or mask it yourself if needed.**
- **What is not sent:** your collection records, tags, icons and other in-app data are **never sent**. Only the screenshots you select for that particular import are transmitted.
- **Recipient:** requests travel over HTTPS **directly from your device to the provider you selected**. **The developer does not receive, relay, store, or have any access to these images.**
- **Your API key:** stored only in your device's Keychain. It is **not synced through iCloud Keychain, never uploaded to the developer**, and never written to logs.
- **The provider's responsibility:** how your chosen provider handles these images is governed by its own privacy policy, which you should review. Usage charges are settled between you and that provider; the developer is not involved.
- **On failure:** if the feature is not configured, the network is unavailable, your quota runs out, or recognition fails, the app **shows the specific reason**, and you can use "Add Manually" instead. The app never sends any image while the feature is unconfigured.

You can turn the feature off or delete the saved API key at any time on the same settings page. Once off, screenshot import is unavailable and the app performs no related network transmission.

## 5. Third-party services

The app contains no third-party SDKs, ad networks, or analytics tools. The only external services involved are:

1. **Apple iCloud / CloudKit**, used to sync your own data, governed by [Apple's Privacy Policy](https://www.apple.com/legal/privacy/);
2. **The model provider you select and configure yourself** (only when you enable screenshot import as described in section 4): you supply the API key and connect directly; the developer is not an intermediary.

## 6. Children's privacy

The app collects no data from anyone, including children. Its content is suitable for all ages.

## 7. Data security

Your collection data never leaves your device and your own iCloud space; the app itself does not store or transmit your collection data to developer servers. On-device and iCloud data are protected by iOS security mechanisms and Apple's encrypted transport and storage respectively.

If you enable screenshot import as described in section 4, **the screenshot images you select** are transmitted over HTTPS directly to the provider you selected. That transmission does not pass through the developer and is limited to the scope described in section 4.

## 8. Changes to this policy

If this policy changes, we will note it via app update notes or by updating the effective date on this page. Continued use of an updated version constitutes acceptance of the revised policy.

## 9. Contact

Questions about this policy or our privacy practices: bjfqdclf@icloud.com

---

**ICP filing**：沪ICP备2026067993号 · **App filing no.**：沪ICP备2026067993号-1A · [MIIT filing system](https://beian.miit.gov.cn/)
