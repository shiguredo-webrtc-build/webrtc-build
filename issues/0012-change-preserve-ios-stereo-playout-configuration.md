# ADM の再初期化後も stereo 出力設定を保持する

- Created: 2026-09-07
- Completed: 2026-12-02
- Branch: feature/m150.7871
- Polished: {YYYY-MM-DD}

## 目的

MediaEngine の終了と再初期化によって stereo 出力設定が失われることを防ぎ、利用側で未接続の PeerConnection を保持する回避策を不要にする。

## 現状

調査対象は `m150.7871.3.2` と `ios_stereo_audio_output.patch` である。

- `AudioDeviceIOS::SetStereoPlayout` は再生パラメーターのチャンネル数を変更する。
- `AudioDeviceIOS::Init` は共有設定の希望値からパラメーターを初期化するため、同じ ADM で `Terminate` と `Init` を実行すると stereo の指定が失われる。
- `ConnectionContext` は MediaEngine の利用数が 0 になると終了処理を実行する。PeerConnectionFactory を保持するだけでは設定を維持できない。
- Sora iOS SDK の PR #381 は、`stereoMediaEngineAnchor` として未接続の PeerConnection を保持してこの状態遷移を避けている。

## 設計方針

- 利用者が指定した stereo 出力設定を、AudioUnit の現在の形式や初期化状態とは分けて ADM の寿命まで保持する。
- 再初期化時には保持した設定を `AudioDeviceIOS` と `AudioDeviceBuffer` のチャンネル数へ一貫して反映する。
- 新しい ADM の既定値は mono とし、初期化前に stereo を無効化した場合も再初期化後に反映する。
- AudioUnit 初期化後の設定変更を拒否する既存の制約を維持する。終了後に変更できる条件は明文化する。
- 設定値の getter と利用可否の判定について、未初期化時を含む既存の契約との整合を確認する。OS の物理的な出力チャンネル数とは区別する。
- 現在の公開 API を維持する。音声制御 API 全体の統合設計は既存 issue 0010 で扱う。

## 対応ブランチと依存関係

ユーザー指定の例外として、`feature/m150.7871` で対応する。
Sora iOS SDK の PR #381 に含める issue 0131 は、本 issue を含むビルドの取り込み後に対応する。
エラー時の状態遷移は issue 0011 の修正と整合させる。

## テスト方針

実際の ADM と PeerConnection を使い、stereo 設定後の初期化・終了・再初期化と、PeerConnection の利用数が 0 になる遷移を検証する。
mono、stereo の無効化、複数回の再初期化を含め、モックやスタブは使用しない。

## 完了条件

- 同じ ADM の再初期化後も指定した stereo 出力設定が保持される。
- 新しい ADM の既定値と、明示的に mono を指定した場合の挙動が変わらない。
- ADM、AudioDeviceBuffer、AudioUnit のチャンネル数が整合する。
- 未接続の PeerConnection を保持せずに、MediaEngine の終了と再初期化を経ても stereo 出力を継続できる。
- 設定変更と getter のライフサイクル上の契約が説明され、検証結果が記録されている。

## 解決方法

stereo 出力設定を ADM の構築時に確定させ、`Init()` のたびに再適用する形で保持した。

### 実装

- `418ce63`（m150.7871.3.3）で `AudioDeviceModuleIOS` に `stereo_playout_enabled_on_init_` を追加し、未初期化時の `SetStereoPlayout()` は設定値だけを保持、`Init()` で `AudioDeviceIOS` と `AudioDeviceBuffer` に適用するようにした。`Terminate()` 後も同じ ADM で設定が維持される。
- `94956d4`（0020、m154.8037.1.2 以降）で、公開 API を `RTCAudioDeviceModule` の `initWithBypassVoiceProcessing:stereoPlayoutEnabled:` に変更し、`AudioDeviceModuleIOS` の設定を構築時定数 `stereo_playout_enabled_` にした。`setStereoPlayoutEnabled:` / `stereoPlayoutEnabled` は削除した。`Init()` のたびに `SetStereoPlayout(stereo_playout_enabled_)` を呼ぶ動作は維持している。
- `AudioDeviceModuleIOS::SetStereoPlayout()` は `AudioDeviceBuffer` の playout channels を 2 にし、`AudioDeviceIOS::SetStereoPlayout()` は `playout_parameters_.channels` を 2 にする。`AudioDeviceIOS::CreateAudioUnit()` は 2ch のとき `RemoteIOAudioUnit` を生成する。
- `AudioDeviceModuleIOS::Terminate()` は `audio_device_` と `audio_device_buffer_` を破棄するため、再 `Init()` では新しい `AudioDeviceIOS` に構築時設定が再適用される。

### 検証

m156 の `ios_sdk` 向け音声パッチを適用したソース（`_source/ios_sdk/webrtc/src`）で以下を確認した。

- `AudioDeviceModuleIOS::Init()` が `SetStereoPlayout(stereo_playout_enabled_)` を呼ぶこと。
- `Terminate()` 後に再 `Init()` すると、新しい `AudioDeviceIOS` に同じ stereo 設定が適用されること。
- `AudioDeviceIOS::CreateAudioUnit()` が 2ch のとき `RemoteIOAudioUnit` を選ぶこと。
- `RTCStereoAudioOutputTests` の `checkDeferredInitializationWithStereo:` が `Init()` → `Terminate()` → `Init()` 後の `StereoPlayout` と `GetPlayoutAudioParameters` を検証していること。

この checkout ではビルドと XCTest は未実行である（`_build/ios_sdk` が空）。上記は実ソースとテストコードの確認までで、テストの実行結果は記録していない。

### 残課題

- MediaEngine / PeerConnection を使った stereo の再初期化テストはない。`RTCAudioDeviceModuleThreadingTests` の factory ライフタイムテストは mono のみである。
- Sora iOS SDK 側の `stereoMediaEngineAnchor` 削除はこのリポジトリ外であり、未確認である。
- `patches/ios_stereo_audio_output.md` は 0020 後の init 引数 API に追随しておらず、削除済みの `setStereoPlayoutEnabled:` / `stereoPlayoutEnabled` を案内している。更新が必要である。
- 本 issue の「現在の公開 API を維持する」は 0020 で前提が変わった。setter/getter を削除して init 引数へ変更した判断は 0020 による。
