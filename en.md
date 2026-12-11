# FanBox Privacy Policy

**Effective date: December 11, 2026**

FanBox ("the app") is developed and maintained by independent developer Anhua Lei. This policy explains how the app handles your information. **In short: the developer collects no personal data, and your collection records live only on your device and in your own iCloud. "AI screenshot recognition" and "AI tag icons" are optional features that require you to configure a third-party model provider yourself; once enabled, the app sends the relevant content — the screenshots you select, or the tag name and description you type — directly from your device to the provider you choose (see section 4).**

## 1. Data we do not collect

The app has no user accounts, registration, or login (your iCloud account is managed by the system, not by the app). We therefore do not collect:

- Identity information such as name, email, or phone number
- Location data
- Contacts, photo metadata, or device identifiers
- Usage analytics or crash statistics (no analytics or advertising SDKs are integrated)
- Any tracking data (no cookies, no cross-app tracking)

## 2. Where your collection data lives

Records you create (names, prices, purchase dates, channels, photos, preorder and balance information, notes, and the product screenshots you use for AI analysis — see section 4.1) are stored only:

1. **On your device**, in the app's local database;
2. **In your own iCloud space**, when sync is enabled, via Apple CloudKit's **private database**, syncing across your devices.

Data in a CloudKit private database is accessible **only by you** through your Apple account. **The developer cannot read, access, or back up any of your collection data.**

## 3. Backup file import and export

Exporting and importing **backup files** happens entirely on your device: you choose where exported files go and which files to import. Nothing passes through any server; the developer neither participates in nor can obtain these files.

("Import from screenshots" is a separate feature that does involve network transmission — see section 4.)

## 4. AI features: screenshot recognition and icon generation (optional, requires your own setup)

FanBox offers two optional AI features — **recognizing an item from a screenshot** and **generating a
tag icon**. Neither has an on-device fallback model. Both require you to enter **your own third-party
model endpoint and API key** under Settings > Personalization > AI Recognition (presets for common
providers, plus any OpenAI-compatible endpoint). They are **off by default**.

**4.1 Recognizing items from screenshots**

- **What is sent:** **the product screenshots you select**, as images. They are downscaled and
  compressed on-device before upload (long edge ≈ 1280 px), but **their content is not cropped or masked**.
- **⚠️ Important:** everything visible in a screenshot travels with it — which can include **shipping
  addresses, shop names, account nicknames or order details**. Please check each screenshot before selecting it.
- **Who receives it:** your device sends the request over HTTPS **directly to the provider you chose**.
  **The developer does not receive, relay, store, or have any access to these images.**
- **What is not sent:** your other app data (collection records, notes, tags, icons) is not part of the request.
  Only the screenshots you picked for that import are sent.
- **Kept on your records:** the screenshots used for analysis are **retained on that item record** rather
  than discarded — a "View analysis screenshots" button in the item detail lets you inspect the originals at
  any time (it also lets an interrupted recognition resume and lets you audit what was sent). If iCloud sync
  is on, that record — including those images — goes to **your own private CloudKit database** (section 2),
  and they are also included in backup files you export. Neither ever passes through us. Deleting the item
  deletes them; **this version has no way to clear only the analysis screenshots while keeping the item** (see
  the pre-release list in section 3).

**4.2 Generating tag icons**

- **What is sent:** only **the tag name and description text you typed**, plus the app's style prompt.
  **Your item photos, collection records and tag list are not sent.**
- **Who receives it:** again, your device connects **directly to the image provider you configured**.
  The returned image is used **only as a tag icon on your own devices** — the app has no feed, sharing or
  publishing channel, so generated images do not leave your device (except inside your own private CloudKit
  database and backup files you export).

**4.3 Facts that apply to both features**

- **Your API key** lives only in your device Keychain: **it is not synced through iCloud Keychain, never
  uploaded to the developer, and never written to logs.**
- **Generated images are downloaded without the Authorization header** — credentials are used only on the
  initial request to your provider, never forwarded to a third-party storage host.
- **On-device request log:** to help diagnose failures and timeouts, FanBox keeps a summary of each call
  **on your device only** (**at most 200 entries**, with **API keys and image/base64 payloads stripped**).
  These entries are **never uploaded to us and never synced to iCloud**, and you can erase them in
  Settings > AI Recognition.
- **Your provider's responsibilities:** how the provider you choose handles this content is governed by its
  own privacy policy, and any usage fees are settled between you and that provider.
- **Failure handling:** if nothing is configured, the network is unavailable, your quota is exhausted or a
  call fails, the app tells you why, and you can always add items manually.
  **Nothing is sent while you have not configured a provider.**

You can turn these features off, or delete the stored API key, at any time on the same settings screen.

## 5. Third-party services

The app contains no third-party SDKs, ad networks, or analytics tools. The only external services involved are:

1. **Apple iCloud / CloudKit**, used to sync your own data, governed by [Apple's Privacy Policy](https://www.apple.com/legal/privacy/);
2. **The model provider you select and configure yourself** (only when you enable the screenshot recognition or icon generation described in section 4): you supply the API key and connect directly; the developer is not an intermediary.

## 6. Children's privacy

The app collects no data from anyone, including children. Its content is suitable for all ages.

## 7. Data security

Your collection data never leaves your device and your own iCloud space; the app itself does not store or transmit your collection data to developer servers. On-device and iCloud data are protected by iOS security mechanisms and Apple's encrypted transport and storage respectively.

If you enable the AI features described in section 4, **the screenshot images you select** (recognition) or **the tag name and description you type** (icon generation) are transmitted over HTTPS directly to the provider you selected. That transmission does not pass through the developer and is limited to the scope described in section 4.

## 8. Changes to this policy

If this policy changes, we will note it via app update notes or by updating the effective date on this page. Continued use of an updated version constitutes acceptance of the revised policy.

## 9. Contact

Questions about this policy or our privacy practices: bjfqdclf@icloud.com

---

**ICP filing**：沪ICP备2026067993号 · **App filing no.**：沪ICP备2026067993号-1A · [MIIT filing system](https://beian.miit.gov.cn/)
