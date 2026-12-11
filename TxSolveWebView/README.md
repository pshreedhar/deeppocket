# TxSolve iOS WebView app

A minimal native SwiftUI iOS app that opens https://www.txsolve.com/testdp in WKWebView.

## Included
- JavaScript and JavaScript-created windows enabled
- Persistent default website data store (cookies / website storage)
- Inline HTML5 media, Picture-in-Picture and AirPlay-capable WebKit configuration
- Back/forward swipe gestures
- `target=_blank` and `window.open()` routed into the same WebView
- JavaScript alert, confirm and prompt dialogs
- HTML file upload picker using the iOS Files document picker
- WebKit downloads saved in the app's Documents directory
- Native hand-off for non-http(s) links such as mailto: and tel:
- Camera, microphone, photo-library and location usage descriptions

## Build and install
1. On a Mac, install Xcode (15 or later recommended).
2. Open `TxSolveWebView.xcodeproj`.
3. In **Signing & Capabilities**, select your Apple ID team. Keep the bundle identifier unique if Xcode asks.
4. Connect the iPhone, trust the Mac, select the device and press **Run**.
5. For an installable IPA: choose **Product > Archive**, then **Distribute App** and select an appropriate development/ad hoc distribution method. Export/sign with a provisioning profile that includes your iPhone's UDID for ad hoc installation.

A signed IPA cannot be produced from this source package alone: it must be built and signed with an Apple provisioning profile/certificate for the target device. A free Apple ID can generally run a development build from Xcode, but it is not a substitute for a broadly installable ad hoc IPA.

## Important iOS/WebKit permission note
The app declares usage descriptions, but iOS still controls access. A webpage must request supported permissions and the user must approve them. Some browser APIs/features are restricted by iOS/WebKit and cannot be force-enabled by an app. Location access may require additional native Core Location handling depending on the website's implementation. The website must itself support the relevant upload, camera, microphone, media and download flows.
