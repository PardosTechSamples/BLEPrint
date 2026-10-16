# BLEPrint for macOS (native)

A native SwiftUI + CoreBluetooth version of BLEPrint with the same features as the Python app in the
repository root: Find printer (brand detection by MAC prefix / name / service), Nelko P21 and
Supvan E10 drivers, CSV templates, text and QR labels, fit-to-text, continuous print and the
pause-to-cut prompt.

The Python app stays the cross-platform version (Windows, Linux, macOS). Both use the same protocol
code paths, and the self-test checks that this app's encoders produce **byte-identical** output to the
Python ones.

## Build

Requires macOS 13+ and Xcode (or the Swift toolchain).

```bash
./scripts/build_app.sh        # -> dist/BLEPrint.app (universal: Apple Silicon + Intel)
open dist/BLEPrint.app
```

Allow Bluetooth when macOS asks. The app is ad-hoc signed; on another Mac, right-click → Open the
first time (or `xattr -dr com.apple.quarantine BLEPrint.app`).

## Develop

```bash
swift build                    # app + self-test
swift run BLEPrint             # run without bundling (launch from Terminal for Bluetooth access)
```

Check the encoders against the Python implementation (needs the Python deps installed):

```bash
.build/debug/bleprint-selftest | python3 scripts/compare_python.py ..
```

`scripts/scan.command` and `scripts/e10.command` exercise the Bluetooth layer from Terminal
(scan, and a test print on a Supvan E10).

## Layout

| Path | What |
|---|---|
| `Sources/BLEPrintCore/` | Protocols (Nelko TSPL, Supvan frames + LZMA), rendering, BLE, drivers, CSV |
| `Sources/BLEPrint/` | SwiftUI app |
| `Sources/SelfTest/` | Encoder self-test / Bluetooth test tool |
| `Sources/CLzma/` | liblzma headers (0BSD) for the system liblzma — see `THIRD_PARTY_NOTICES.md` |
