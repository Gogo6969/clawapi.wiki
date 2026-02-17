# Building from Source

## Quick Start

```bash
git clone https://github.com/Gogo6969/clawapi.git
cd clawapi
swift build
```

The debug binary is at `.build/debug/ClawAPIApp`. To run it as a proper macOS app, you need to assemble the `.app` bundle (see below).

## Debug Build (.app bundle)

After `swift build`, assemble the app bundle manually:

```bash
APP_DIR=".build/debug/ClawAPI.app/Contents"
mkdir -p "$APP_DIR/MacOS" "$APP_DIR/Resources"
cp .build/debug/ClawAPIApp "$APP_DIR/MacOS/ClawAPIApp"
cp .build/debug/ClawAPIDaemon "$APP_DIR/MacOS/ClawAPIDaemon"
cp Support/Info.plist "$APP_DIR/"
cp Support/AppIcon.icns "$APP_DIR/Resources/"
echo "APPL????" > "$APP_DIR/PkgInfo"
codesign --force --sign - "$APP_DIR/MacOS/ClawAPIApp"
codesign --force --sign - "$APP_DIR/MacOS/ClawAPIDaemon"
codesign --force --sign - ".build/debug/ClawAPI.app"
open .build/debug/ClawAPI.app
```

## Release Build (Signed & Notarized)

```bash
./build-release.sh
```

This script:
1. Builds in release mode (`swift build -c release`)
2. Assembles the `.app` bundle with Info.plist versioning
3. Code signs with Developer ID and hardened runtime
4. Creates a ZIP for distribution
5. Submits to Apple for notarization
6. Staples the notarization ticket
7. Re-packages the final ZIP

**Requires:**
- Apple Developer ID certificate
- Notarization credentials stored in Keychain (profile: `ClawAPI-Notary`)

## Project Structure

```
Sources/
  Shared/              # Shared library (KeychainService, PolicyStore, OpenClawConfig, etc.)
  ClawAPIApp/          # SwiftUI app (all views)
  ClawAPIDaemon/       # Background daemon
  ClawAPICLI/          # Command-line tool
Support/
  Info.plist           # App metadata
  AppIcon.icns         # App icon
  ClawAPI.entitlements # Code signing entitlements
```

## Requirements

- macOS 14.0+ with Command Line Tools (or Xcode)
- Swift 6.0+
- For release builds: Apple Developer ID certificate
