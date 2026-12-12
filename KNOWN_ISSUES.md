# Known issues

[English](#english) | [日本語](#日本語)

For PadPlay SDK 1.1.0 and the PadPlay app 1.1.0. The full list is in the [documentation](https://petaf.dev/padplay/docs/) (Quick Start, *Requirements* and *What it cannot do (yet)*).

## English

### Connection
- The SDK and the app talk over **PadPlay Link**, the SDK's own encrypted UDP protocol for input, vibration, layouts, sounds and video. No other package is needed.
- The phone must reach the PC over **UDP** (port 7780 by default). Windows Firewall must allow the Unity Editor / your game on Private networks (*Window → PadPlay → PadPlay Debug → Connection* checks it).
- H.264 video is encoded by Windows Media Foundation (Windows x64, Editor and Standalone). Where H.264 cannot be used, video is sent as JPEG.

### Tested setup
| | Tested |
|---|---|
| PC | Windows, NVIDIA GPU (hardware H.264), Direct3D 12 |
| Unity | 6000.6 with a phone. 2022.3.62f3 and 6000.0.84f1 pass the same automated tests |
| Graphics API | Direct3D 12 with a phone; Direct3D 11, Vulkan and OpenGL Core (JPEG) in automated tests |
| Render pipeline | Built-in; URP 17.6 (Unity 6000.6) and URP 14.0.12 (2022.3.62f3) in automated tests |
| Android | Android 10, Samsung Galaxy S9+ (one device) |
| iPhone | iPhone 11 (one device) |

Other GPUs, Windows' software H.264 encoder, macOS / Linux hosts, HDRP and other phones may work but have not been tested yet. Reports from other devices are welcome.

### Limitations
- **Same LAN only.** No internet play. Guest Wi-Fi and "AP isolation" often keep devices from seeing each other.
- **macOS / Linux hosts**: not supported; the host is a Windows PC.
- **HDRP**: not supported yet (planned).
- **Joining from a web browser**: planned; for now every player needs the PadPlay app.
- **Sound on the phone**: the phone plays short clips the game sends (the PadPlay app 1.1.0 or later; Android 8.0 or later), not the game's whole audio output. On iPhone, the first few sounds right after the app starts can be a little softer than the ones after them.
- **One view for several players** is encoded once and shared. When one player's Wi-Fi stays much slower than the others', that player gets a separate encoder (up to *Max Encoders Per View*, 2 by default), so the others keep their picture quality.
- **iPad**: the app runs in the iPhone layout.
- The app's UI is English or Japanese (it follows the phone's language).

## 日本語

### 通信
- SDK とアプリは、入力・振動・ボタンの配置・音・映像を運ぶ SDK 独自の暗号化した UDP の通信 **PadPlay Link** でつながります。ほかのパッケージは要りません。
- スマホから PC へ **UDP**(既定のポート 7780)が届く必要があります。Windows のファイアウォールで Unity のエディタ・ゲームをプライベートネットワークで許可してください(*Window → PadPlay → PadPlay Debug →「接続」* で確かめられます)。
- H.264 の映像は Windows Media Foundation(Windows x64 の Editor と Standalone)で作ります。H.264 が使えない時は JPEG で送ります。

### 確かめた環境
| | 確かめたもの |
|---|---|
| PC | Windows・NVIDIA の GPU(ハードウェアの H.264)・Direct3D 12 |
| Unity | 6000.6 は実機で。2022.3.62f3 と 6000.0.84f1 は同じ自動テストが通る |
| グラフィックス API | Direct3D 12 は実機で。Direct3D 11・Vulkan・OpenGL Core(JPEG)は自動テストで |
| 描画パイプライン | Built-in。URP 17.6(Unity 6000.6)と URP 14.0.12(2022.3.62f3)は自動テストで |
| Android | Android 10、Samsung Galaxy S9+(1 台) |
| iPhone | iPhone 11(1 台) |

ほかの GPU・Windows のソフトウェアの H.264 エンコーダー・macOS / Linux のホスト・HDRP・ほかのスマホでも動く可能性はありますが、まだ確かめていません。ほかの機種で試した結果を教えていただけると助かります。

### 制限
- **同じ LAN の中だけ**で使えます。インターネット越しには使えません。ゲスト用の Wi-Fi や「AP アイソレーション」では端末どうしが見えないことが多いです。
- **macOS / Linux のホスト**: 対応していません。ゲームを動かすのは Windows の PC です。
- **HDRP**: まだ対応していません(予定しています)。
- **Web ブラウザからの参加**: 予定しています。今は遊ぶ人は全員 PadPlay のアプリが要ります。
- **スマホの音**: スマホで鳴るのは、ゲームが送る短い音です(PadPlay アプリ 1.1.0 以降。Android は 8.0 以降)。ゲームの音全体は鳴らしません。iPhone では、アプリを開いてすぐの数回の音が、その後より少し小さいことがあります。
- **複数の人への同じ映像**は 1 回だけエンコードして分け合います。1 人の Wi-Fi だけがずっと遅い時は、その人に別のエンコーダーを使う(*Max Encoders Per View* まで。既定は 2)ので、ほかの人の画質は下がりません。
- **iPad**: アプリは iPhone の画面の形で動きます。
- アプリの画面は英語か日本語です(スマホの言語に合わせます)。
