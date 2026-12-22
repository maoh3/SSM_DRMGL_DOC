# 📥 Download SSM DRMGL (APK)

[🇯🇵 日本語はこちら](#日本語)

SSM DRMGL is a personal Android application developed as a hobby.

It is designed to monitor vehicle information, display gauges, log driving data, and record video with gauge overlays.

The application primarily targets older Subaru vehicles using the SSM2 communication protocol.

The APK is distributed free of charge through GitHub Releases.

---

## 📥 Latest APK Download

### Current Release: v0.93

👉 **[Download SSM DRMGL v0.93](https://github.com/maoh3/SSM_DRMGL_DOC/releases/tag/SSM_DRMGL_0093_releasee)**

Please open the release page and download the APK file from the **Assets** section.

If you want to check previous versions:

👉 [All Releases](https://github.com/maoh3/SSM_DRMGL_DOC/releases)

### Important

- The application is not distributed through Google Play.
- Please download APK files only from the official GitHub repository.
- Check the release notes before installing.
- Compatibility depends on the Android device, vehicle, and communication interface.

---

## 📱 Installation Guide

SSM DRMGL is distributed as an Android APK file.

### Installation Steps

1. Open the v0.93 release page.
2. Locate the **Assets** section.
3. Download the APK file.
4. Open the downloaded APK on your Android device.
5. If Android requests permission to install applications from this source, review the request carefully.
6. Follow the on-screen instructions to complete installation.

### Security Notice

Because the application is distributed outside Google Play, Android may display a security warning.

Please verify that the APK was downloaded from the official GitHub repository.

Do not disable Android security features unnecessarily.

---

## 🚗 Supported Vehicles

SSM DRMGL was developed primarily for Subaru vehicles using the SSM2 protocol.

### Confirmed Vehicle

**Subaru Impreza WRX/STI (GDB, EJ20)**

- SSM2 communication tested on an actual vehicle
- ECU data acquisition confirmed
- Real-time gauge display tested

### Other Subaru Vehicles

Other Subaru vehicles using SSM2 may be compatible.

However, compatibility has not been verified for every model, model year, or ECU.

Available ECU parameters and communication behavior may differ depending on the vehicle.

**Compatibility with vehicles other than the confirmed test vehicle is not guaranteed.**

---

## 🔌 Communication Support

### Subaru SSM2

**Status: Supported**

- USB communication using compatible interfaces
- ECU data acquisition
- Real-time gauge display
- Multi-PID monitoring
- CSV data logging

SSM2 is the primary supported ECU communication protocol.

### ELM327 (Bluetooth)

**Status: Experimental**

Experimental ELM327 Bluetooth support has been introduced during development.

The implementation has included:

- Experimental OBD communication
- Mode 01 response inspection
- Debug-oriented communication testing

ELM327 functionality remains experimental.

Please refer to the release notes for the functionality available in each version.

Stable operation and vehicle compatibility are not guaranteed.

### ISO9141-2 / KWP2000

**Status: Experimental**

- Communication initialization under development
- Disabled by default
- Normal ECU data acquisition is not yet confirmed

### SSM1 / Meter Unit (K-Line)

**Status: Under Investigation**

Communication with older Subaru systems is being investigated.

These protocols should not be considered officially supported.

---

## 📱 Android Requirements

- Android 8.0 or later

### Tested Android Devices

- Amazon Fire HD 10
- Sony Xperia 10 III

Operation on other Android devices may vary depending on:

- Android version
- USB communication support
- Camera capabilities
- Device sensors
- Hardware performance

---

## 🎥 Main Features

SSM DRMGL includes the following functions:

- Real-time ECU monitoring using SSM2
- Dashboard and gauge display
- Video recording with gauge overlays
- Multi-PID CSV data logging
- GPS-based driving information
- G-force display
- Lap timer
- Acceleration measurement
- Gear position estimation

Some functions require compatible ECU communication, GPS, or Android sensors.

Not all features are available on every device or vehicle.

---

## ⚠️ Important Notice

SSM DRMGL is a personal hobby project.

The application is provided free of charge through GitHub Releases.

Development and updates are performed during the developer's spare time.

Updates may be irregular.

### Safety

Please do not operate the application while driving.

Ensure that the Android device does not obstruct the driver's view or interfere with vehicle operation.

The application is not intended to replace factory instruments or safety equipment.

### Disclaimer

The application is provided as-is.

The developer cannot accept responsibility for vehicle damage, ECU communication problems, data loss, accidents, or other issues resulting from the use of the application.

Use the application at your own risk.

### Privacy

The application is distributed outside Google Play to protect the developer's privacy.

For details, please refer to:

👉 [Privacy Policy](PrivacyPolicy.md)

---

## 📚 Documentation

Additional documentation is available below.

- [README](README.md) - Project overview and features
- [Manual](Manual.md) - Application usage
- [Release Notes](ReleaseNotes.md) - Version history
- [Cable Information](Cable_board.md) - Communication cables
- [Support](Support.md) - Troubleshooting
- [Support Project](SupportProject.md) - Development support
- [Demo](demo.md) - Screenshots and examples

---

## 💬 Feedback and Compatibility Reports

SSM DRMGL is developed as a personal project.

Feedback from users is welcome, especially from owners of older Subaru vehicles.

If you have tested the application, the following information would be helpful:

- Vehicle model and model year
- ECU type, if known
- Communication interface or cable
- Android device
- Successful or unsuccessful communication
- Problems or requested features

Please avoid posting personal information or sensitive vehicle data.

Feedback and bug reports can be submitted through GitHub Issues.

👉 [GitHub Issues](https://github.com/maoh3/SSM_DRMGL_DOC/issues)

---

## ☕ Support the Project (Optional)

If you would like to support development, you can contribute through Buy Me a Coffee.

👉 [Buy Me a Coffee](https://buymeacoffee.com/ssmdrmglapq)

Support is entirely optional.

Thank you for your interest in this project.

---

<a id="日本語"></a>

# 🇯🇵 日本語版

SSM DRMGL は、個人が趣味で開発している Android 向けの車載アプリです。

走行中の映像を録画しながら、ECUから取得した情報をゲージ表示し、録画映像に重ねることができます。

主に、SSM2通信に対応した少し古い世代のスバル車を対象として開発しています。

アプリは GitHub Releases から無料でダウンロードできます。

---

## 📥 最新 APK ダウンロード

### 現行公開版：v0.93

👉 **[SSM DRMGL v0.93 をダウンロード](https://github.com/maoh3/SSM_DRMGL_DOC/releases/tag/SSM_DRMGL_0093_releasee)**

上記リンクからリリースページを開き、**Assets** にあるAPKファイルをダウンロードしてください。

過去のバージョンはこちらから確認できます。

👉 [リリース一覧](https://github.com/maoh3/SSM_DRMGL_DOC/releases)

### 注意事項

- Google Playでは配布していません。
- APKは公式GitHubリポジトリからダウンロードしてください。
- インストール前にリリースノートを確認してください。
- Android端末や車種によって動作状況が異なる場合があります。

---

## 📱 インストール方法

SSM DRMGL は APK形式で配布しています。

### インストール手順

1. v0.93のリリースページを開きます。
2. **Assets** を確認します。
3. APKファイルをダウンロードします。
4. Android端末でダウンロードしたAPKを開きます。
5. インストール元の許可を求められた場合は、ファイルの入手元を確認したうえで必要な許可を行います。
6. 画面の案内に従ってインストールします。

### セキュリティについて

Google Play以外からインストールするため、Androidのセキュリティ警告が表示される場合があります。

必ず公式GitHubリポジトリからダウンロードしたファイルであることを確認してください。

不要なセキュリティ機能の無効化は行わないでください。

---

## 🚗 対応車種

SSM DRMGL は、主にSSM2通信を使用するスバル車向けに開発しています。

### 実車確認済み

**スバル インプレッサ WRX/STI（GDB・EJ20）**

- 実車でSSM2通信を確認
- ECU情報の取得を確認
- リアルタイムゲージ表示を確認

### その他のスバル車

SSM2通信に対応した他のスバル車でも動作する可能性があります。

ただし、すべての車種・年式・ECUで動作確認を行っているわけではありません。

車種やECUによって、通信方法や取得できる情報が異なる場合があります。

**実車確認済み車両以外での動作は保証していません。**

---

## 🔌 対応通信方式

### Subaru SSM2

**対応状況：対応済み**

- 対応USBインターフェースによる通信
- ECU情報の取得
- リアルタイムゲージ表示
- 複数パラメータの監視
- CSVログ記録

SSM2は、本アプリの主要なECU通信方式です。

### ELM327（Bluetooth）

**対応状況：実験的対応**

ELM327 Bluetooth通信については、開発過程で実験的な機能を導入しています。

これまでに実装した内容には、以下が含まれます。

- 実験的なOBD通信
- Mode 01の応答確認
- Debug画面での通信確認

ELM327は引き続き実験的な機能です。

各バージョンで利用できる機能については、リリースノートを確認してください。

安定動作や車種ごとの互換性は保証していません。

### ISO9141-2 / KWP2000

**対応状況：実験段階**

- 通信初期化を開発中
- デフォルトでは無効
- 通常のECUデータ取得は未確認

### SSM1 / メーターユニット（K-Line）

**対応状況：調査中**

古い世代のスバル車向け通信方式についても調査しています。

現時点では正式対応機能ではありません。

---

## 📱 Android動作環境

- Android 8.0以上

### 動作確認済み端末

- Amazon Fire HD 10
- Sony Xperia 10 III

その他のAndroid端末については、以下の条件によって動作が異なる可能性があります。

- Androidのバージョン
- USB通信への対応
- カメラ機能
- 各種センサー
- 端末の処理性能

---

## 🎥 主な機能

SSM DRMGLには、以下の機能があります。

- SSM2によるリアルタイムECU情報取得
- ダッシュボード・ゲージ表示
- ゲージを重ねた走行動画の録画
- 複数PIDのCSVログ記録
- GPSを利用した走行情報表示
- G表示
- ラップタイマー
- 加速計測
- ギアポジション推定

一部の機能は、Android端末のセンサー、GPS、ECU通信などに依存します。

すべての端末・車種で全機能が利用できるわけではありません。

---

## ⚠️ 注意事項

SSM DRMGLは、個人が趣味で開発しているアプリです。

GitHub Releasesを通じて無料で公開しています。

開発や更新は個人の空き時間で行っているため、更新頻度は不定期です。

### 安全について

運転中にアプリを操作しないでください。

Android端末の設置によって運転者の視界を妨げたり、車両操作に支障が出たりしないよう注意してください。

本アプリは、車両の純正計器や安全装置の代わりとなるものではありません。

### 免責事項

本アプリは現状のまま提供しています。

車両の故障、ECU通信トラブル、データの消失、事故、その他本アプリの利用に伴う損害について、開発者は責任を負いません。

利用者自身の責任において使用してください。

### プライバシーについて

開発者のプライバシー保護のため、Google PlayではなくGitHub Releasesから配布しています。

詳細はプライバシーポリシーを参照してください。

👉 [プライバシーポリシー](PrivacyPolicy.md)

---

## 📚 関連ドキュメント

詳しい情報は、以下のドキュメントを参照してください。

- [README](README.md) - アプリ概要・対応機能
- [マニュアル](Manual.md) - 使用方法
- [リリースノート](ReleaseNotes.md) - 更新履歴
- [通信ケーブル情報](Cable_board.md) - 対応ケーブルについて
- [サポート](Support.md) - トラブルシューティング
- [開発支援](SupportProject.md) - 開発支援について
- [デモ](demo.md) - スクリーンショット・使用例

---

## 💬 感想・動作報告・要望について

SSM DRMGLは個人開発のアプリです。

特に、古い世代のスバル車に乗っている方からの感想や動作報告を歓迎しています。

実際に使用された方は、以下の情報を教えていただけると今後の開発の参考になります。

- 車種・年式
- ECUの種類（分かる場合）
- 使用した通信ケーブル
- Android端末
- 通信の成功・失敗
- 不具合や追加してほしい機能

個人情報や車両に関する機密情報は投稿しないようお願いします。

不具合報告や要望は、GitHub Issuesから受け付けています。

👉 [GitHub Issues](https://github.com/maoh3/SSM_DRMGL_DOC/issues)

---

## ☕ プロジェクト支援（任意）

開発を応援していただける場合は、Buy Me a Coffeeから支援できます。

👉 [Buy Me a Coffee](https://buymeacoffee.com/ssmdrmglapq)

支援は完全に任意です。

SSM DRMGLに興味を持っていただき、ありがとうございます。
