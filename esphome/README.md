# ESPHome B2500 Recovery Gateways

These configs are meant to be copied into:

```text
/srv/docker-ansible/homeassistant/esphome/config/
```

They follow the existing local package style:

- `common/base.yaml` keeps OTA, native API, captive portal, logger, and web UI.
- `common/hw_esp32_s3_devkitc.yaml` targets ESP32-S3 DevKitC-1.
- `common/b2500_gateway_base.yaml` loads `tomquist/esphome-b2500` and BLE.
- `common/b2500_v2_storage.yaml` is a reusable package for one B2500.
- `b2500-attic-1.yaml` monitors B141 and 320D (existing names 1 and 2).
- `b2500-attic-2.yaml` monitors 52C3 and 50D7, named by BLE suffix.

The WiFi package is intentionally referenced as `common/wifinordkorea.yaml` and
not stored here with a real password.

Use **BLE** MACs, not WiFi addresses. The previous Attic 2 targets were
`00:9C:17:E0:19:5C` and `60:32:3B:D1:34:BB`. They can be restored by adding
the storage package again with distinct names and IDs. These assignments
are not physical battery numbers.

## Recovery

The ESPs do not provision, reset, or set output on startup. Keep their web
UI, OTA and native API on a trusted network. Do not enable debug logging
while provisioning: the component logs command bytes, including credentials.

1. Check the BLE MAC and **Battery Responding** before trusting a reading.
   **BLE Connected** only checks the link. Responding requires a runtime
   packet within 35 seconds (with 10-second polling); other sensors can
   retain old readings. **Restart ESP Gateway** restarts only the ESP.
2. **Restore WiFi** copies the gateway's current WiFi settings to that
   battery. Verify WiFi Connected before proceeding. Both provisioning
   buttons require a matching device MAC and recent replies.
3. **Restore MQTT** replaces the battery's broker. This disables direct
   Marstek cloud access. Add the battery's reported type and BLE MAC to
   hm2mqtt first. The default destination is the anonymous hm2mqtt proxy on
   port 1890, not the upstream Mosquitto listener. Override
   `b2500_proxy_host` and `b2500_proxy_port` per gateway as needed.
   The driver requires nonempty fields, so each client uses its own BLE
   MAC as username and a disposable password. This configuration is **not**
   for an authenticated broker. Verify a fresh local hm2mqtt update;
   MQTT Connected alone does not identify the broker.

## CT follow

For a compatible B2500 on [hm2mqtt](https://github.com/tomquist/hm2mqtt),
set `meter-mac` to AstraMeter's fixed CT MAC **before** `meter-type=ct002`.
Enable adaptive mode, then set the connected phase for the installation.
Check the full consumer ID in current CT002 requests. Phase `0` means
inspection, not active control. This site uses phase A for its aggregate
reading. Confirm actual output separately when there is usable charge.

**Enable CT Follow** only enables adaptive mode; it does not assign a meter
or phase. **Force CT Follow Reboot** also reboots the battery after 3 seconds.
Use battery reboot only as manual recovery, not for normal control.

## Deployment

Initial flashing still needs USB or ESPHome Web Installer. After the first
flash, the shared `common/base.yaml` enables ESPHome OTA and the port-80 web UI,
so later updates are WiFi flashable from the ESPHome dashboard.

Tested with ESPHome 2026.11.1. From the dashboard config directory:

```sh
esphome compile b2500-attic-1.yaml b2500-attic-2.yaml
esphome upload b2500-attic-2.yaml --device <verified-gateway-ip>
```
