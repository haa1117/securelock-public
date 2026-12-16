<div align="center">

<img src="assets/branding/app-icon.webp" alt="Applocker: Lock Gallery Photo icon" width="110" />

# Applocker: Lock Gallery Photo

**An app locker and private gallery: lock apps with a PIN, pattern or fingerprint, and keep photos and videos out of the shared gallery.**

**Android**<br/>
Flutter · Dart · Kotlin · Firebase · Play Billing

![Flutter](https://img.shields.io/badge/Flutter-Dart-02569B?logo=flutter&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?logo=android&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?logo=kotlin&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?logo=firebase&logoColor=black)

<img src="assets/screenshots/securelock-lock-apps.webp" width="230" alt="Store graphic showing fingerprint and PIN unlock for locked apps" />
&nbsp;&nbsp;&nbsp;
<img src="assets/screenshots/securelock-app-list.webp" width="230" alt="Store graphic showing the list of apps with lock toggles" />
<br/><sub>Google Play listing artwork.</sub>

</div>

---

## Get the App

<p>
  <a href="https://play.google.com/store/apps/details?id=co.fwglobal.applocker"><img alt="Get it on Google Play" src="https://img.shields.io/badge/Google%20Play-Android-414141?style=for-the-badge&logo=googleplay&logoColor=white" /></a>
</p>

<!-- fw-sale:start -->
## Reach & Availability

| | |
|---|---|
| **Product sale** | This is a Future Watch product and it is **available to buy or license** for your own business. [Ask about buying Applocker](https://futurewatch.co/contact?type=product&ref=securelock) or email [hassanalialvi1117@gmail.com](mailto:hassanalialvi1117@gmail.com). |
<!-- fw-sale:end -->

## Product at a Glance

| | |
|---|---|
| **What it is** | App lock plus a private vault for photos, videos and documents |
| **Platform** | Android |
| **Unlock** | PIN, pattern or fingerprint |
| **Recovery** | Recovery question, or erase everything and start again |
| **Native code** | Kotlin lock service, boot receiver and vault helpers |

## Product Showcase

Screenshots are the graphics from the app's Google Play listing.

<table>
  <tr>
    <td align="center"><img src="assets/screenshots/securelock-lock-apps.webp" width="200" alt="Store graphic showing fingerprint and PIN unlock for locked apps"/><br/><sub><b>Lock apps</b><br/>Fingerprint or PIN</sub></td>
    <td align="center"><img src="assets/screenshots/securelock-app-list.webp" width="200" alt="Store graphic showing the list of apps with lock toggles"/><br/><sub><b>App list</b><br/>Choose what to lock</sub></td>
    <td align="center"><img src="assets/screenshots/securelock-gallery-lock.webp" width="200" alt="Store graphic showing private photos and videos behind a PIN"/><br/><sub><b>Gallery lock</b><br/>Private albums</sub></td>
    <td align="center"><img src="assets/screenshots/securelock-lock-types.webp" width="200" alt="Store graphic showing PIN, pattern and fingerprint options"/><br/><sub><b>Lock types</b><br/>PIN, pattern, fingerprint</sub></td>
  </tr>
</table>

## Key Features

- **App lock.** Pick installed apps and require an unlock before they open.
- **Private vault.** Move photos, videos and documents into folders that stay inside the app.
- **Three unlock methods.** PIN, pattern or the device's fingerprint sensor.
- **Auto-lock timing.** Choose how quickly the app locks itself after you leave; turning the screen off always locks.
- **Recovery.** A recovery question, offered after repeated wrong attempts.

## Engineering Highlights

### Knowing when the user has really left
- **Problem:** the app goes to the background for its own system screens too: the file picker, the fingerprint prompt, the share sheet.
- **Approach:** a lock guard ignores backgrounding that the app itself caused, treats very short pauses as screen transitions, and always locks when the screen turns off.
- **Outcome:** the vault locks when the user leaves and stays open while the app is doing its own work.

### Never storing the secret
- **Problem:** a lock app that keeps the PIN or pattern readable defeats its own purpose.
- **Approach:** only a salted hash of the PIN, pattern and recovery answer is stored; entry is checked by hashing again.
- **Outcome:** the secret itself is not on disk.

### Native services where Flutter cannot reach
- **Problem:** watching for a locked app and covering it has to work while the Flutter UI is not running.
- **Approach:** a Kotlin service and boot receiver handle locking, connected to the Flutter screens through platform channels.
- **Outcome:** locking continues after the app is closed and after a restart.

More: [docs/ENGINEERING_CHALLENGES.md](docs/ENGINEERING_CHALLENGES.md).

## Architecture

<p align="center">
  <img src="assets/diagrams/system-overview.svg" alt="Applocker: Lock Gallery Photo system overview" width="900" />
</p>

```mermaid
flowchart TD
    subgraph L0["Screens"]
        N0_0["App lock"]
        N0_1["Vault"]
        N0_2["Recovery"]
        N0_3["Settings"]
    end
    subgraph L1["App services"]
        N1_0["Lock guard"]
        N1_1["Credential store"]
        N1_2["Media import"]
    end
    subgraph L2["Android"]
        N2_0["Lock service"]
        N2_1["Boot receiver"]
        N2_2["Biometrics"]
    end
    subgraph L3["Cloud"]
        N3_0["Firebase"]
        N3_1["Crash reporting"]
    end
    L0 --> L1
    L1 --> L2
    L2 --> L3
```

Details: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Technology Stack

| Layer | Technology |
|---|---|
| App | Flutter, Dart |
| Native | Kotlin |
| Unlock | local_auth, salted hashing |
| Media | image_picker, file_picker, video_player, pdfrx |
| Services | Firebase (Firestore, Crashlytics), in_app_purchase, ad mediation |

## Documentation

| Read | For |
|---|---|
| [Product overview](docs/PRODUCT_OVERVIEW.md) | What it does and for whom |
| [Technical case study](docs/TECHNICAL_CASE_STUDY.md) | Context, approach and key decisions |
| [Architecture](docs/ARCHITECTURE.md) | Layers and flows |
| [Engineering challenges](docs/ENGINEERING_CHALLENGES.md) | Problem, approach, trade-offs, outcome |
| [Privacy and source](docs/PRIVACY_AND_SOURCE.md) | What is and is not published |

## Source Code

This repository is a portfolio showcase for a production application. Production source code is maintained privately. See [RIGHTS.md](RIGHTS.md) for usage terms.
