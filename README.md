# 会話録音の iOS 試作

2016 年の Xcode プロジェクトです。`AVAudioRecorder` で m4a を録り、再生します。画面は録音ボタンと再生ボタンだけです。

## 構成

- `Recorder2.xcodeproj`
- `Recorder2/ViewController.swift` 録音と再生
- `Recorder2/AppDelegate.swift`
- `Recorder2Tests/`

Swift 2 時代の API（`NSNumber(float:)` など）のままです。現在の Xcode では手直しなしにはビルドできません。
