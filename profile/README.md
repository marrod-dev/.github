# marrod.dev · Android samples

Small, runnable Android apps for topics that the official documentation covers only briefly.
Each sample is a complete app, not a snippet: you can build it, run it on real devices and read
a step-by-step walkthrough in its README.

## Samples

| Sample | What it shows | Key APIs |
|---|---|---|
| [**BTSensorLink**](https://github.com/marrod-dev/BTSensorLink) | Streaming live sensor data between two phones over Bluetooth Classic | RFCOMM sockets, discovery via `BroadcastReceiver`, `SensorManager` + `callbackFlow`, a simple binary protocol |
| [**WifiChatCompose**](https://github.com/marrod-dev/WifiChatCompose) | An end-to-end encrypted chat between two phones over Wi-Fi Direct, no router or server needed | `WifiP2pManager`, group-owner negotiation, TCP sockets, ECDH key exchange, AES-GCM, `NEARBY_WIFI_DEVICES` |
| [**LocalMark**](https://github.com/marrod-dev/LocalMark) | Places on a map with photos, synced to the cloud | Maps Compose, Fused Location, Places SDK, Geocoding REST, camera capture via `FileProvider`, Firebase Auth, Firestore, Storage |

All samples use Kotlin, Jetpack Compose and Material 3, with a deliberately simple architecture
(manual dependency injection, `StateFlow`), so the topic stays in focus.

## How these samples are made

The samples are built with AI assistance, mostly for the UI and the documentation.
I design, review and test every sample on real devices before it lands here.

## Apps

The apps I publish on Google Play: **[marrod.dev](https://marrod.dev)**.
