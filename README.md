# The Dutchman EQ

Precision meets Musicality.

The Dutchman EQは、現代的なグラフィカル・パラメトリックEQの操作性と、アナログEQならではの音楽的なフィルター特性を融合したイコライザープラグインです。
精密な周波数補正から、積極的なトーンシェイピングまで。複数のフィルター特性と独自のAnalog Stageにより、素材や目的に応じた柔軟な音作りを実現します。
特定のヴィンテージ機器を模倣するのではなく、歴史的なアナログ回路と現代のデジタル信号処理、それぞれの長所を取り入れた独自のサウンドデザイン。
ミキシング、マスタリング、ライブ配信、日常のリスニングまで、幅広い用途を想定して設計されています。

Multi-Curve Filter Design
複数のフィルター設計思想を採用。単なる周波数・ゲイン・Qの調整にとどまらず、目的に応じてフィルターの応答特性そのものを選択できます。

Independent Analog Stage
EQフィルターとは独立したアナログキャラクター処理。周波数補正と音色の質感を分けてコントロールでき、過度なサチュレーションに頼らない音作りが可能です。

High-Precision DSP
64-bit浮動小数点演算を活用した高精度な信号処理。繊細な周波数補正から積極的なイコライジングまで対応します。

Interactive Graphical EQ
周波数応答を視覚的に把握しながら、直感的に操作できるグラフィカルインターフェース。

Pre / Post Real-Time Analyzer
処理前後のスペクトラムを切り替えて表示。必要なときだけ使用できる、耳による判断を補助するアナライザー。

[macOS Universal AU／VST3](https://github.com/fenrirlone9395/The-Dutchman-EQ/releases/download/v1.0.0/The-Dutchman-EQ-v1.0.0-macOS-Universal.zip) · [Windows x64 VST3](https://github.com/fenrirlone9395/The-Dutchman-EQ/releases/download/v1.0.0/The-Dutchman-EQ-v1.0.0-Windows-x64.zip) · [v1.0.0 リリース](https://github.com/fenrirlone9395/The-Dutchman-EQ/releases/tag/v1.0.0)

![The Dutchman EQ。POST RTA と EQ カーブを表示](Screenshots/VST3.png)

## インストール

DAW を終了して ZIP を展開し、使用するバンドルを次のフォルダに配置します。DAW を開き、プラグインを再スキャンしてください。

| 環境 | 形式 | 配置先 |
| --- | --- | --- |
| macOS 14 以降、Apple Silicon／Intel | AU | `~/Library/Audio/Plug-Ins/Components/` |
| macOS 14 以降、Apple Silicon／Intel | VST3 | `~/Library/Audio/Plug-Ins/VST3/` |
| Windows x64 | VST3 | `C:Program FilesCommon FilesVST3` |

以前の版を使用している場合は、同じ形式のバンドルを置き換えてください。macOS 版はアドホック署名付きで、Developer ID 署名・Apple 公証は未実施です。Windows 版は未署名です。

## 操作

- **EQ** は HP／LP、Low／High Shelf、6本の Bell で構成します。ノードのドラッグで周波数とゲインを調整し、ホイールで Bell の Q を変えます。Shift で微調整、ノードのダブルクリックで有効／無効を切り替えます。
- **CURVE** は各 Bell のカーブです。**ANALOG** は EQ 後段の全体ステージで、Clean、Modern British、Vintage British、Vintage Tube を選べます。
- **RTA** は PRE で入力、POST で AnalogStage と出力ゲインを通った最終出力を表示します。初期値は OFF です。エディターを閉じるか非表示にすると解析を停止します。
- **入出力メーター** はピークとクリップを表示します。メーターをクリックすると保持値をリセットできます。

モノ／ステレオと Float32／Float64 処理に対応します。固定レイテンシーは **56サンプル**で、バイパス時も Dry の時間を揃えます。先行版の設定とオートメーションに使う44個のパラメータ ID を保持しています。

## 検証

macOS では Apple Silicon と Rosetta の両方で AU／VST3 のロードを確認し、CTest、AU strict、VST3 pluginval レベル5に合格しています。Windows x64 は CI 上で CTest と pluginval レベル5に合格しています。Intel Mac 実機と Windows DAW での手動操作は未検証です。

## ライセンス

個人・商用の音楽制作に使える無償の独自ライセンスで、バイナリを配布しています。制作音源に対するクレジットやロイヤリティは不要です。 [利用条件](LICENSE.txt) · [第三者ライセンス表記](THIRD_PARTY_NOTICES.md)
