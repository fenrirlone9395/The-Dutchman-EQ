
# The Dutchman EQ

**Precision meets Musicality.**

The Dutchman EQは、現代的なグラフィカル・パラメトリックEQの操作性と、<br>
アナログEQならではの音楽的なフィルター特性を融合したイコライザープラグインです。

精密な周波数補正から、積極的なトーンシェイピングまで。<br>
複数のフィルター特性と独自のAnalog Stageにより、素材や目的に応じた柔軟な音作りを実現します。

特定のヴィンテージ機器を模倣するのではなく、<br>
歴史的なアナログ回路と現代のデジタル信号処理、それぞれの長所を取り入れた独自のサウンドデザイン。

ミキシング、マスタリング、ライブ配信、日常のリスニングまで、<br>
幅広い用途を想定して設計されています。

![The Dutchman EQ。POST RTA と EQ カーブを表示](Screenshots/VST3.png)

---

## Download

**Latest Release — v1.0.1**

- **[macOS Universal — AU / VST3](https://github.com/fenrirlone9395/The-Dutchman-EQ/releases/download/v1.0.1/The-Dutchman-EQ-v1.0.1-macOS-Universal.zip)**
- **[Windows x64 — VST3](https://github.com/fenrirlone9395/The-Dutchman-EQ/releases/download/v1.0.1/The-Dutchman-EQ-v1.0.1-Windows-x64.zip)**

[リリースノート — v1.0.1](https://github.com/fenrirlone9395/The-Dutchman-EQ/releases/tag/v1.0.1)

---

## Features

### Multi-Curve Filter Design

複数のフィルター設計思想を採用。<br>
単なる周波数・ゲイン・Qの調整にとどまらず、目的に応じてフィルターの応答特性そのものを選択できます。

### Independent Analog Stage

EQフィルターとは独立したアナログキャラクター処理。<br>
周波数補正と音色の質感を分けてコントロールでき、過度なサチュレーションに頼らない音作りが可能です。

### High-Precision DSP

64-bit浮動小数点演算を活用した高精度な信号処理。<br>
繊細な周波数補正から積極的なイコライジングまで対応します。

### Interactive Graphical EQ

周波数応答を視覚的に把握しながら、直感的に操作できるグラフィカルインターフェース。

### Pre / Post Real-Time Analyzer

処理前後のスペクトラムを切り替えて表示。<br>
必要なときだけ使用できる、耳による判断を補助するアナライザー。

---

## インストール

DAWを終了してZIPを展開し、使用するバンドルを次のフォルダに配置します。<br>
DAWを開き、プラグインを再スキャンしてください。

| 環境 | 形式 | 配置先 |
| --- | --- | --- |
| macOS 14以降（Apple Silicon / Intel） | AU | `~/Library/Audio/Plug-Ins/Components/` |
| macOS 14以降（Apple Silicon / Intel） | VST3 | `~/Library/Audio/Plug-Ins/VST3/` |
| Windows x64 | VST3 | `C:\Program Files\Common Files\VST3\` |

以前の版を使用している場合は、同じ形式のバンドルを置き換えてください。

**署名について**

- macOS版：アドホック署名付き。Developer ID署名・Apple公証は未実施です。
- Windows版：未署名です。

---

## 操作

### EQ

HP / LP、Low / High Shelf、6本のBellで構成します。

| 操作 | 機能 |
| --- | --- |
| ノードのドラッグ | 周波数・ゲインの調整 |
| マウスホイール | BellのQを調整 |
| Shift | 微調整 |
| ノードのダブルクリック | 有効 / 無効の切り替え |

### CURVE

各Bellのフィルターカーブを選択します。

### ANALOG

EQ後段に配置された、全体のサウンドキャラクターをコントロールする独立したステージです。

以下の4つのモードから選択できます。

- Clean
- Modern British
- Vintage British
- Vintage Tube

### RTA

リアルタイム・スペクトラムアナライザー。

| モード | 表示内容 |
| --- | --- |
| OFF | 解析停止（初期値） |
| PRE | プラグインへの入力信号 |
| POST | Analog Stageと出力ゲインを通った最終出力信号 |

エディターを閉じるか非表示にすると解析を停止します。

### 入出力メーター

ピークとクリップを表示します。<br>
メーターをクリックすると保持値をリセットできます。

### プリセット（PRESET / LOAD / SAVE）

下部フッターから `.dutchmaneq` 形式のプリセット保存・読込・一覧切替・初期化（`Reset to Default`）が行えます。<br>
保存後に音色パラメータを変更するとプリセット名に `*` が表示されます。プリセットの読込・初期化時も `Bypass` と `RTA` 表示モードは維持されます。

---

## Technical Specifications

| 項目 | 仕様 |
| --- | --- |
| チャンネル構成 | Mono / Stereo |
| 信号処理 | Float32 / Float64 |
| 固定レイテンシー | 56 samples |
| プラグイン形式 | AU / VST3（macOS）、VST3（Windows） |
| パラメータID | 44 |

バイパス時もDryの時間を揃えます。<br>
先行版の設定とオートメーションに使う44個のパラメータIDを保持しています。

---

## 検証

### macOS

- Apple SiliconおよびRosetta環境でのAU / VST3ロード確認
- CTest：PASS
- AU strict：PASS
- VST3 pluginval Level 5：PASS

### Windows x64

- CI環境でのCTest：PASS
- VST3 pluginval Level 5：PASS

**未検証項目**

- Intel Mac実機での動作
- Windows DAWでの手動操作

---

## ライセンス

個人・商用の音楽制作に使える無償の独自ライセンスで、バイナリを配布しています。

制作音源に対するクレジットやロイヤリティは不要です。

- [利用条件](LICENSE.txt)
- [第三者ライセンス表記](THIRD_PARTY_NOTICES.md)
