# North changes to this fork

Native changes North Transit made on top of upstream `react-native-multi-ble-peripheral`. Bug numbers refer to the bug files in North's documents folder (`~/Documents/Startup/North/Bugs/`).

| Bug | Change | Version |
|---|---|---|
| #003 | Write events reach JS: listener ids normalized (`f4e35d0`) | 0.1.9 |
| #005 | `stopAdvertising` clears `advertiseCallbacks[id]` so advertising can restart | 0.1.10 |
| #011 | `invalidate()` releases advertisers and GATT servers on a JS reload; one GATT server per peripheral (closed on stop, closed before reopen); callbacks answer on the server that got the request; CCCD writes always answered; no events into a dead React instance; diagnostic logging | 0.1.11 |
| #007 | `notifyDevice(serviceUuid, characteristicUuid, value, deviceId)`: notify one subscribed device instead of all; write events carry `device` on iOS too (Android already did) | 0.1.12 |
| — | TX power for proximity: `txPowerInScanResponse` option puts the TX power level in the scan response (the advertisement is full); `includeTxPowerLevel` now works (native read `includeTxPower` only) | unreleased (branch `feat/scan-response-tx-power`) |

Logs: `adb logcat -s ReactNativeMultiBlePeripheral`.
