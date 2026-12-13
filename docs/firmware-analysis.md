# Firmware analysis

[← Back to README](../README.md)

> [!IMPORTANT]
> No firmware has been read from a device and no firmware image has been analysed in this project yet. This page collects the publicly documented facts and the analysis plan.

## 1. Firmware distribution

IKEA distributes LILJEBAGGE firmware as a Matter OTA image listed in the CSA Distributed Compliance Ledger (DCL):

| Field | Value | Source |
|---|---|---|
| Vendor ID | 4476 (0x117C), "IKEA of Sweden AB" | [DCL vendor record](https://on.dcl.csa-iot.org/dcl/vendorinfo/vendors/4476) |
| Product ID | 20480 (0x5000), "LILJEBAGGE radiator thermostat", part number E2497, device type 769 | [DCL model record](https://on.dcl.csa-iot.org/dcl/model/models/4476/20480) |
| Software versions | 16842752 ("1.1.0"), 16842758 ("1.1.6") | [DCL model versions](https://on.dcl.csa-iot.org/dcl/model/versions/4476/20480) |
| 1.1.6 OTA image | Listed with an `otaUrl` on `ota.matter.ikea.com`, about 510 kB, SHA-256 checksum, minimum applicable version 1.1.0 | DCL software-version record for 16842758 |

The OTA image has **not** been downloaded or analysed for this repository yet. The older IKEA TRÅDFRI Zigbee firmware feed is a separate service and, at the time of research, did not contain LILJEBAGGE.

The [Home Assistant issue 196913](https://github.com/home-assistant/core/issues/196913) reports community observations on firmware 1.1.6 (valve not closing, calibration offsets) and mentions a static analysis of the public OTA image by a participant. Those findings have not been reproduced here.

## 2. Image formats

| Format | Description | Source |
|---|---|---|
| Matter OTA (`.ota`) | Matter OTA header wrapping the platform image; on Silicon Labs created with `commander ota create --type matter` | Silicon Labs Matter OTA documentation |
| GBL | Gecko Bootloader upgrade format: tagged container (header, application data, optional signature, end tag with CRC32). Signing with ECDSA-P256, optional AES-128-CTR encryption | [UG489](https://www.silabs.com/documents/public/user-guides/ug489-gecko-bootloader-user-guide-gsdk-4.pdf) |

Open question: is the GBL payload inside the LILJEBAGGE `.ota` signed and/or encrypted? If it is unencrypted, static analysis of the application code is possible without touching hardware.

## 3. Boot chain and security features of the EFR32MG24

| Element | Function | Configurable state – relevant question |
|---|---|---|
| Secure Engine (HSE, Secure Vault High) | Root of trust, key storage, debug access control | SE firmware version? |
| Secure boot (RTSL) | SE verifies the first-stage image before releasing the Cortex-M33 from reset | `SECURE_BOOT_ENABLE`, certificate-based, anti-rollback, page lock – set in OTP? |
| Gecko Bootloader | Verifies and installs GBL upgrade images; can enforce signed/encrypted images and secure boot of the application | Which bootloader version, which keys? |
| Debug lock | Standard / secure / permanent | See [debug-interface.md](debug-interface.md#lock-states-on-series-2-from-silicon-labs-series-2-and-series-3-secure-debug) |
| Matter attestation | DAC, PAI and certification declaration in flash; DAC private key managed via PSA crypto | Must be preserved in any experiment |

Key OTP settings are one-time programmable. Silicon Labs documents that programming the secure-boot key and flags is irreversible, and that "erase device" does not reset them.

## 4. Analysis plan

1. **Read-only security status** via SWD (J-Link + Simplicity Commander, or CMSIS-DAP + OpenOCD master): debug lock, device erase, secure debug, secure boot, SE version.
2. **Firmware backup** only if the debug port is open: read main flash, USERDATA, and record the device's unique ID. Store backups privately – they contain device-specific credentials and must never be published.
3. **Static analysis of the public OTA image** (separate decision; image to be obtained from the DCL-listed URL): parse the Matter OTA header and GBL tags, check for encryption and signatures, identify the bootloader interface and the SDK version.
4. **Functional analysis**: motor drive and end-stop detection, valve calibration (vendor cluster, if any), temperature measurement and control loop, display protocol.
5. **Feasibility study** for alternative firmware based on the above.

## 5. Constraints for an alternative firmware

- If secure boot is enabled with IKEA's key, unsigned code will not run, and this cannot be undone by erasing the device.
- If debug is permanently locked, there is no hardware path for new firmware except through the vendor's signed update mechanism.
- A replacement firmware cannot legitimately present IKEA's Matter device attestation; it would need test attestation (accepted by development controllers) or run a different protocol (Zigbee, plain Thread).
- Valve control is safety-relevant (overheating, frost protection). Any experimental firmware must be tested off the radiator.
