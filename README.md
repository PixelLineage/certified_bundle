# Certified Bundle

This folder builds the runtime certified bundle consumed by Updater and
keystore2.

Input files:

- `keybox.xml`: Android attestation keybox XML. The compiler uses the `ecdsa`
  key and the first three certificates from its chain.
- `fingerprint.xml`: certified build properties and bundle version.

Output:

- `certified_bundle.bin`: binary bundle for hosting at
  `https://raw.githubusercontent.com/PixelLineage/res/refs/heads/main/certified_bundle.bin`.
  Updater installs it on-device as `/data/certified/certified_bundle.bin`.

Format:

```text
magic: "PLCERT01"
version: u32 little-endian
fingerprint_len: u32 little-endian
fingerprint: UTF-8
security_patch_len: u32 little-endian
security_patch: UTF-8
initial_sdk_len: u32 little-endian
initial_sdk: UTF-8
ec_private_key_len: u32 little-endian
ec_private_key: DER
cert1_len: u32 little-endian
cert1: DER
cert2_len: u32 little-endian
cert2: DER
cert3_len: u32 little-endian
cert3: DER
```

Build:

```bash
./compile_bundle.sh
```

You can also pass explicit paths:

```bash
./compile_bundle.sh keybox.xml fingerprint.xml certified_bundle.bin
```

Updater JSON metadata:

```json
{
  "response": [
    {
      "datetime": 1710000000,
      "filename": "ota.zip",
      "certified": 10
    }
  ]
}
```
