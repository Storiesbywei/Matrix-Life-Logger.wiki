# Development Guide

## Local Setup

```bash
brew install swiftlint xcbeautify gh
swift package resolve
xcodebuild -scheme MatrixLifeLogger -destination \
'platform=visionOS Simulator,name=Apple Vision Pro 4K' build
```
