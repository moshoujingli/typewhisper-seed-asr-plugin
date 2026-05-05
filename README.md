# SeedASRPlugin

A community streaming-transcription plugin for [TypeWhisper](https://github.com/TypeWhisper/typewhisper-mac) that connects to [Volcengine Seed ASR 2.0](https://console.volcengine.com/ark/region:ark+cn-beijing/model/detail?Id=seedasr-streaming).

- Real-time streaming transcription via custom binary WebSocket protocol
- Optional boosting tables for domain vocabulary
- Credentials stored in macOS Keychain

## Install

Download the latest `SeedASRPlugin.zip` from [Releases](../../releases) and unzip into `~/Library/Application Support/TypeWhisper/Plugins/`. Restart TypeWhisper.

Configure in TypeWhisper Settings → Transcription engine → Seed ASR 2.0: paste your Ark API key plus your Volcengine resource ID.

## Build from source

Requires Xcode 15+ on macOS 14+. The xcodeproj references `TypeWhisperPluginSDK` from the TypeWhisper main repo via a sibling-directory path.

```bash
# 1. Clone TypeWhisper as a sibling directory
git clone https://github.com/TypeWhisper/typewhisper-mac.git ../typewhisper-mac

# 2. Build
xcodebuild -project SeedASRPlugin.xcodeproj -target SeedASRPlugin -configuration Release \
  SYMROOT="$(pwd)/build" \
  CODE_SIGN_IDENTITY="-" CODE_SIGNING_REQUIRED=NO CODE_SIGNING_ALLOWED=NO \
  MACOSX_DEPLOYMENT_TARGET=14.0

# 3. Package
cd build/Release
ditto -c -k --keepParent SeedASRPlugin.bundle SeedASRPlugin.zip
```
