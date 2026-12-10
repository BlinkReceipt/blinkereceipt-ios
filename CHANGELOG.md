## 2.63.0
#### REMOVED
- Gmail OAuth provider removed; Gmail via IMAP (`BREReceiptProviderGmailIMAP`) is unchanged.
- Dependencies on `GoogleSignIn`, `GoogleAPIClientForREST/Gmail`, `GTMAppAuth` and `AppAuth` removed. Host apps can now use any GoogleSignIn version alongside BlinkEReceipt.

#### CHANGED
- BlinkReceipt dependency raised to 1.77.1.
- `BREReceiptProviderGmail` is deprecated. `beginOAuthForProvider:withViewController:andCompletion:` called with it completes immediately with an error and presents no UI; remote scrape by email with it fails with `BREReceiptRemoteErrorInvalidProvider`, and `openURL:options:provider:` returns `NO`.
- `BREReceiptManager.googleClientId` is deprecated and ignored.
- Gmail accounts previously linked via OAuth stay linked. Fetching e-receipts or starting a remote scrape for one reports an error for that account and continues with the other linked accounts. Remove them with `signOutFromAccount:withCompletion:` or `signOutWithCompletion:`.

## 2.62.0
#### CHANGED
- BlinkReceipt dependency raised to 1.76.1.
- AccountLinking dependency raised to 3.1.33: the hidden web view keeps running while the app is in the background, page messages that arrive after an action has ended are ignored, and the SDK no longer signs in with stored credentials from the background (such actions end as an authentication failure so the host can ask the user to re-link).

#### FIXED
- Background order fetch: the background refresh task now stays alive until the sync finishes instead of ending while the retailer page was still loading. Together with AccountLinking 3.1.33 this restores background syncing for retailers such as Costco.
- Background refresh: a session that ends with any terminal error now completes the background task immediately instead of running into the 25 s watchdog, which iOS counted against future background refreshes.
- Removed an unreachable push notification handler from `BRDigitalManager`.

## 2.61.0
#### ADDED
- Automated e-receipt scrape: opt-in periodic background scrape of linked Gmail accounts. Each run creates the same backend scrape jobs as the manual remote scrape; receipts are parsed server-side and delivered to the configured client endpoint.
- `BREReceiptManager`: `enableAutoScrapeWithIdentifier:` method — registers the background task handler at app launch.
- `BREReceiptManager`: `autoScrapeEnabled` property — host-persisted opt-in gate; the schedule follows the Gmail sign-in state while enabled.
- `BREReceiptManager`: `autoScrapeInterval` property — automated scrape interval override; default 24 hours, minimum 12 hours.
- `BREReceiptManager`: `autoScrapeCompletion` — reports each account's created job (`jobId`, `account`, `error`) on the main queue.
- `BRAccountLinkingErrorReVerifyRequired` error code — reported through the `grabNewOrdersForRetailer:` completion and `backgroundFetchCompletion` when a linked account requires re-verification; treat it as a prompt to re-authenticate the account.

#### CHANGED
- BlinkReceipt dependency raised to 1.73.0.

#### FIXED
- Accounts linked before 2.60.0 could silently stop background syncing after upgrading (surfacing as `error_internal`), with one affected account also blocking syncs for every other linked account on the device. Affected accounts now report `isAuthenticated == NO` so host apps can offer re-authentication, they no longer block other accounts, and the failure is recorded for backend visibility.
- Fetching orders for such an account from an active app now automatically re-verifies it and resumes the fetch — a single sync both repairs the account and returns orders. When no login can be presented (background execution, inactive app, or another operation already running for the retailer), the fetch reports `BRAccountLinkingErrorReVerifyRequired` instead of a generic internal error, and `cancelConnection:` reaches the resumed fetch.

## 2.60.1
#### FIXED
- Resolved a crash affecting the Account Linking experience.

## 2.60.0
#### ADDED
- `isAuthenticated` property to `BRAccountLinkingConnection`.
- New error type `BRAccountLinkingErrorSystemTerminated`.
- New error type `BRSetupIMAPResultEnabled2FAAccountRequired`.
- Support for `BRAccountLinkingRetailerTemu` (US).
- Support for `BRAccountLinkingRetailerAliExpress` (US).
- Support for `BRAccountLinkingRetailerThriveMarket` (US).
- `BRAccountLinkingManager`: `linkAccount(with:withCompletion:)` method.
- `BRAccountLinkingManager`: `loginUser(forLinkedRetailer:withCompletion:)` method.

#### CHANGED
- Minimum iOS version raised to iOS 15. iOS 13 and 14 are no longer supported. This aligns with current Xcode toolchain requirements and improves long-term stability.
- Removed all deprecated logic from `BRAccountLinkingManager`.
- General extraction improvements for Asda, Grubhub, and Home Depot
- Improved authentication handling for Seamless, ShopRite, Food Lion, and AliExpress.
- Amazon: updated date handling
- Enhancements to login and verification flows
- Performance and reliability improvements
- Improved compatibility across supported merchants
- Included updates to improve Walmart authentication reliability
- Updates to background handling to improve stability and reliability

#### FIXED
- Intermittent crash when Account Linking is active, caused by non-JSON-safe types (e.g. `Date`) surfacing during serialization. Affects users with 1 or more linked accounts.
- `dictionaryForSerializing()` now returns only JSON-safe types. Direct use with `JSONSerialization` no longer produces type errors.
- Random crash when executing `grabNewOrdersForRetailer`.

#### REMOVED
- `BRAccountLinkingManager`: `linkRetailerWithConnection` method.
- `BRAccountLinkingManager`: `verifyRetailerWithConnection(with:withCompletion:)` method.
- Support for `BRAccountLinkingRetailerDrizly` retailer.
- Support for `BRAccountLinkingRetailerTacoBell`

## 2.52.0
#### CHANGED
- Binary optimizations

## 2.51.0
#### CHANGED
- Binary optimizations

## 2.50.0
#### CHANGED
- Binary optimizations

## 2.49.0
#### CHANGED
- Binary optimizations

## 2.48.0
#### CHANGED
- Binary optimizations

## 2.47.0
#### CHANGED
- Binary optimizations

## 2.46.0
#### CHANGED
- Binary optimizations

## 2.45.5
#### CHANGED
- Binary optimizations

## 3.0.0-beta.2

#### ADDED
- `isAuthenticated` property in BRAccountLinkingConnection
- New BRAccountLinkingErrorSystemTerminated error

**BRAccountLinkingManager**
- Added linkAccount(with:withCompletion:) method
- Added loginUser(forLinkedRetailer:withCompletion:) method

**BRDigitalManager**
- Added enableSilentPush(withToken:) method for collecting push notification token
- Added didReceiveRemoteNotification(userInfo:fetchCompletionHandler:) method for executing Grab Orders Operation via silent push

#### CHANGED 
- Removed support for `BRAccountLinkingRetailerDrizly` retailer

**BRAccountLinkingManager**
- Removed linkRetailerWithConnection method
- Removed verifyRetailerWithConnection(with:withCompletion:) method

## 2.45.4
#### CHANGED
- Binary optimizations

## 3.0.0-beta.1

#### ADDED
- `isAuthenticated` property in BRAccountLinkingConnection
- New BRAccountLinkingErrorSystemTerminated error

**BRAccountLinkingManager**
- Added linkAccount(with:withCompletion:) method
- Added loginUser(forLinkedRetailer:withCompletion:) method

**BRDigitalManager**
- Added enableSilentPush(withToken:) method for collecting push notification token
- Added didReceiveRemoteNotification(userInfo:fetchCompletionHandler:) method for executing Grab Orders Operation via silent push

#### CHANGED 
- Removed support for `BRAccountLinkingRetailerDrizly` retailer

**BRAccountLinkingManager**
- Removed linkRetailerWithConnection method
- Removed verifyRetailerWithConnection(with:withCompletion:) method

## 2.45.3
#### CHANGED
- Binary optimizations

## 2.45.1
#### CHANGED
- [BRMailCore v1.0](https://github.com/BlinkReceipt/BRMailCore/releases/tag/1.0.0)

## 2.45.0
#### ADDED
New error types:
1. BRAccountLinkingErrorWebViewClosed
2. BRAccountLinkingErrorUnsupportedRetailer

#### FIXED
A random crash when executing in background

#### CHANGED  
Increase minimum  target to iOS13
The default value of webviewAuthEnabled (BRAccountLinkingConnection) is now true
Removed following merchants:
1. Bed Bath & Beyond
2. Giant Eagle
3. H-E-B
4. HyVee
5. Kohls
6. Macy’s
7. Marshalls
8. Nike
9. Rite Aid
10. TJ Maxx
11. Staples

## 2.44.0
#### CHANGED
- Binary optimizations

## 2.43.1
- New flow for Gmail IMAP that allows e2e authentication inside a WebView

## 2.43.0
- New, simplified authentication flow for Gmail IMAP that automates the enabling of two-factor authentication and app-password creation.
CHANGED
- Improved Samples Response page

## 2.42.1
- Account Linking [v2.90.7](https://github.com/BlinkReceipt/br_account_linking/blob/master/CHANGELOG.md)

## 2.42.0
- Account Linking [v2.90.0](https://github.com/BlinkReceipt/br_account_linking/blob/master/CHANGELOG.md)
- A new way to connect retailer accounts, via the retailer’s web page (`Retailer Webview Authentication`)
- Added support for `Coles (AU)` and `Woolworths (AU)`
- Fixed
  * `BRAccountLinkingRetailerCarrefourUK` -> `BRAccountLinkingRetailerCarrefourES`
  * `BRAccountLinkingRetailerAliExpress` -> `BRAccountLinkingRetailerAliExpressUK`
- Removed all deprecated logic from BRAccountLinkingManager.

## 2.41.0
- Binary optimizations

## 2.40.0
- Binary optimizations

## 2.39.1
- Support new Gmail IMAP 2FA flow

## 2.39.0
- Resolved an issue with Gmail IMAP authentication
- Added Privacy Manifest

## 2.38.0
- Account Linking [v2.11.0](https://github.com/BlinkReceipt/br_account_linking/blob/master/CHANGELOG.md)
- Add `Amazon (AU)` support

## 2.37.0
- Account Linking [v2.10.0](https://github.com/BlinkReceipt/br_account_linking/blob/master/CHANGELOG.md)

## 2.36.0
- Binary optimizations

## 2.35.0
- Account Linking [v2.9.0](https://github.com/BlinkReceipt/br_account_linking/blob/master/CHANGELOG.md)

## 2.34.0
- Account Linking [v2.8.0](https://github.com/BlinkReceipt/br_account_linking/blob/master/CHANGELOG.md)

## 2.33.0
- Account Linking [v2.7.0](https://github.com/BlinkReceipt/br_account_linking/blob/master/CHANGELOG.md)

## 2.32.0
- Added Gmail IMAP stability improvements

## 2.31.0
- Account Linking [v2.6.5](https://github.com/BlinkReceipt/br_account_linking/blob/master/CHANGELOG.md)
- Added support for a new YahooV2 email provider 

## 2.30.0
- Account Linking [v2.6.0](https://github.com/BlinkReceipt/br_account_linking/blob/master/CHANGELOG.md)
- Add `Postmates` support

## 2.29.2
- Support new Gmail IMAP setup flow
- Account Linking [v2.5.23](https://github.com/BlinkReceipt/br_account_linking/blob/master/CHANGELOG.md)

## 2.29.1
- Account Linking [v2.5.19](https://github.com/BlinkReceipt/br_account_linking/blob/master/CHANGELOG.md)

## 2.29.0
- Account Linking stability improvements

## 2.28.1
- Fixed an issue with `updateConnection` function that was causing a merchant to be linked automatically

## 2.28.0
- Account Linking v2.5.0
    - Add ability to cancel active Account Linking operation
    - Add ability to see current Account Linking version
    - Add ability to fetch orders in a background task
    - Linking account is no longer needed to verify its credentials
    - General flow improvements and bug fixes
    - More info: https://github.com/BlinkReceipt/br_account_linking/blob/master/CHANGELOG.md
- Fix detection of wrong gmail password in IMAP linking

## 2.27.0
- Parsing improvements

## 2.26.1
- Remove `SimpleKeychain` dependency

## 2.26.0
- Stability improvements

## 2.25.2
- Fix initial IMAP setup URL for AOL

## 2.25.1
- Fix iOS 16 crash in IMAP library

## 2.25.0
- Merchant Connection update to v2.4.1, see: https://github.com/BlinkReceipt/br_account_linking/blob/master/CHANGELOG.md
- Add defensive code for crash in `BREReceipManager` related to sub-products

## 2.24.0
- Support new Gmail IMAP setup flow

## 2.23.0
- Merchant Connection update to v2.3.22, see: https://github.com/BlinkReceipt/br_account_linking/blob/master/CHANGELOG.md
- Revert to official `GoogleSignIn` pod since they reinstated support for adding scope during authentication
- Properly return sub-products in e-receipt scrape results

## 2.22.0
- Merchant Connection update to v2.3.13, see: https://github.com/BlinkReceipt/br_account_linking/blob/master/CHANGELOG.md

## 2.21.1
- Fix crash in on-device e-receipt scraping
- Fix bug preventing prod intel results for certain items in Merchant Connection results

## 2.21.0
- Merchant Connection update to v2.3.8, see: https://github.com/BlinkReceipt/br_account_linking/blob/master/CHANGELOG.md
- Allow linking IMAP accounts with pre-existing App Passwords
- Better documentation of e-receipt remote scraping + Merchant Connection errors
- Fix wrong key name when saving e-receipt store addresses
- Add `BREReceiptManager.countryCode` property to improve parsing of non-US e-receipts
- Populate more properties on `BRScanResults` object even when parsing fails
- Add `BRScanResults.ereceiptIsValid` property to provide determination of whether a given email that was scraped is an e-receipt (as opposed to promotional or marketing material)

## 2.20.1
- Merchant Connection update to v2.3.0, see: https://github.com/BlinkReceipt/br_account_linking/blob/master/CHANGELOG.md
- Fix bug linking multiple IMAP accounts

## 2.20.0
- Merchant Connection update to v2.2.2, see: https://github.com/BlinkReceipt/br_account_linking/blob/master/CHANGELOG.md
- Ability to link IMAP account with existing App Password
- Improve logging of Amazon errors

## 2.19.0
- Merchant Connection update to v2.2.0, see: https://github.com/BlinkReceipt/br_account_linking/blob/master/CHANGELOG.md
- Fix bug in prod intel for Merchant Connections

## 2.18.0
- Fix bug detecting login page for Amazon.ca
- Merchant Connection update to v2.1.1 see: https://github.com/BlinkReceipt/br_account_linking/blob/master/CHANGELOG.md
- Update minimum supported iOS version to iOS 11

## 2.17.0
- Improved logging for Merchant Connections
- Fix bug preventing product intelligence data from populating for certain merchants

## 2.16.0
- Merchant Connection update to v2.1.0, see: https://github.com/BlinkReceipt/br_account_linking/blob/master/CHANGELOG.md
- Fix timing issue preventing Amazon scraping in certain rare cases
- Better differentiation of unlinking accounts and clearing order history

## 2.15.0
- Merchant Connection update to v2.0.0, see: https://github.com/BlinkReceipt/br_account_linking/blob/master/CHANGELOG.md
- Add `clientMerchantName` property for client-specific variations of merchant names
- Support Amazon.ca parsing
- Add method to pass in .eml data for remote e-receipt scrape

## 2.14.0
- Migrate to XCFramework packaging
- Switch to private fork of `GoogleSignIn` to maintain current UX
- Gmail IMAP setup: Handle case of different account already signed in via cookies
- Merchant Connection update to v1.2.9, see: https://github.com/BlinkReceipt/br_account_linking/blob/master/CHANGELOG.md

## 2.13.0
- Merchant Connection updated to v1.2.7, see: https://github.com/BlinkReceipt/br_account_linking/blob/master/CHANGELOG.md
- Support for Gmail IMAP setup for German language accounts

## 2.12.1
- Fix Amazon scraping hang due to shutdown of Prime Now service

## 2.12.0
- Add property `BREReceiptManager.remoteScrapeUserDateCutoff` that allows setting a user-specific cutoff date for remote e-receipt scraping

## 2.11.2
- Fix crash when scraping or starting remote scrape for single `BREmailAccount`

## 2.11.1
- E-Receipts: Support multiple linked accounts (breaking change)

## 2.10.0
- Better parsing of dates from Gmail headers

## 2.9.0
- Account Linking: Improvements to Starbucks, Walgreens, and Home Depot integrations
- Fix for AOL IMAP setup
- Fix for scenario where prod intel data overwrites original fields parsed from retailer order history

## 2.8.1
- Add new e-receipt properties: `ereceiptEmailSubject`, `ereceiptMerchantEmail`, `ereceiptShippingCosts`, `currencyCode`
- Internal logging to capture unexpected date formats in email headers
- Support parsing Amazon e-gift cards
- Fix Yahoo/AOL IMAP setup

## 2.7.0
- Rename `ereceiptOrderNum` -> `ereceiptOrderNumber` for consistency with Android
- Add `ereceiptEmailProvider` property
- Account Linking: add new retailers
- Account Linking: add method to reset history for individual retailers
- Account Linking: fix to OTA update process
- Account Linking: unlinking methods are now asynchronous to properly account for removal of cookies

## 2.6.0
- Fix date formatting issue in cutoff date for Gmail and Outlook SDK integrations
- Detect CAPTCHA page in Yahoo IMAP setup
- Account Linking: Fix wrong # remaining in `grabNewOrdersWithCompletion:` callback
- Account Linking: Add method to grab orders for a single account
- Account Linking: Fix duplicate data bug
- Account Linking: Better support for parsing subtotal + taxes
- Account Linking: Add many additional retailers
- Account Linking: Fix bug when encountering CAPTCHA during Walmart login
- Account Linking: Improved login speed for most retailers

## 2.5.0
- Add method in `BRAccountLinkingManager` to grab orders for a specific retailer
- Fix bug using incorrect date serialization for computing e-receipt parsing cutoff date
- Fix bug passing back incorrect `ordersRemaining` property in account linking callback

## 2.4.1
- Support internal interface changes in BlinkReceipt SDK v1.15.0

## 2.4.0
- Fix bug detecting the end of 2FA enrollment for Gmail IMAP setup
- Add main SDK version check for standalone build
- Fix bug for certain IMAP accounts failing to return results
- Fix retain cycle in Outlook authentication provider via private fork
- Enable testing of e-receipt scraping using arbitrary senders
- Add `searchUntilDate` property to restrict e-reeipt scraping to specific window
- Fix bug displaying Amazon login page to users in case of verification needed
- Support new Prime Now order detail format

## 2.3.0
- Account linking login improvements

## 2.2.0
- E-receipt aggregation mode
- Add Shipt and Starbucks to Account Linking

## 2.1.0
- Support day & date cutoff for Account Linking
- Populate `BRScanResults.eReceiptEmailId` property correctly to enable deduplication of emails across multiple devices, or app uninstalls/reinstalls
- Add `BRScanResults.eReceiptOrderStatus` property
- Fix crash for existing AOL/Yahoo IMAP users migrating to new version
- Add `BREReceiptManager.senderWhitelist` property to restrict e-receipt senders that are searched for, and speed up processing

## 2.0.2
- Make Gmail IMAP setup more reliable
- Handle Amazon UK 2FA authentication
- Fix bug in verification of Amazon credentials
- Fix bug retrieving user email after Outlook authentication

## 2.0.1
- Automatic migration of Amazon credentials for existing users to Account Linking

## 2.0.0
- Beta release of Account Linking
- Incorporate Amazon parsing into Account Linking
- Support Amazon UK parsing
- Support specific cutoff date for Account Linking and E-Receipts
- Fix IMAP integration crash

## 1.0.4
- Add umbrella header for Swift interoperability with `BlinkEReceiptStatic`

## 1.0.3
- Fix bug due to backwards-incompatible change introduced in BlinkReceipt v1.9.0

## 1.0.2
- Fix podspec versioning to enable functioning with BlinkReceipt v1.9.x

## 1.0.1
- Adjust podspec dependencies to avoid duplicate frameworks

## 1.0.0
- Updated to new Outlook and Gmail SDKs to eliminate dependency on deprecated `UIWebView`
- Beta support for Gmail IMAP linking
- Improved logging for Amazon parsing errors

## 0.0.9
- Better detection of IMAP authentication errors
- Fix bug not clearing Amazon credentials in memory when calling `clearAmazonCredentials`
- New properties for DKIM/ARC authentication and orders fulfilled by 3rd party
- Expose `possible_products` in e-receipt results

## 0.0.8
- Update for compatibility with BlinkReceipt SDK 1.8.6
- Add experimental Gmail IMAP provider

## 0.0.7
- Fix crash due to null values

## 0.0.6
- Fix hang for accounts that have no Prime Now history

## 0.0.5
- Fix issue with Prime Now order parsing
- Speed up parsing of all pages

## 0.0.4
- Add purchase type property for Amazon and e-receipts
- Parsing for Amazon Pantry, Amazon Fresh, and Prime Now orders
- Amazon parsing results are returned incrementally, rather than in one batch at the end
- Faster parsing of Amazon orders
