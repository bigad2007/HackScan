<div align="center">

<p><a href="README.md">English</a> · <a href="README.ko.md">한국어</a> · <b>日本語</b> · <a href="README.zh.md">中文</a></p>

<img src="https://capsule-render.vercel.app/api?type=rect&height=150&color=0:000000,50:0d0221,100:000000&text=HACKSCAN&fontSize=56&fontColor=00F5D4&desc=AI%20%E3%82%B2%E3%83%BC%E3%83%A0%E3%83%81%E3%83%BC%E3%83%88%E6%A4%9C%E5%87%BA%20%C2%B7%2011%E7%A8%AE%20%C2%B7%2013%E3%83%A9%E3%82%A6%E3%83%B3%E3%83%89%E3%81%AE%E3%82%A2%E3%83%B3%E3%82%B5%E3%83%B3%E3%83%96%E3%83%AB&descAlignY=73&descSize=15&stroke=9B5DE5&strokeWidth=1" alt="HACKSCAN" width="100%" />

# 🔍 HackScan

**動画を1本上げるだけで、AI が11種類のチートを分析し、怪しい場面をタイムスタンプで指し示します。**

<a href="https://bigad2007.github.io/HackScan/"><img src="https://img.shields.io/badge/OPEN_THE_APP-00F5D4?style=for-the-badge&logo=googlechrome&logoColor=000000" alt="Live demo" /></a>
<img src="https://img.shields.io/badge/HTML-9B5DE5?style=for-the-badge&logo=html5&logoColor=000000" alt="HTML" />
<img src="https://img.shields.io/badge/Groq_LLM-00F5D4?style=for-the-badge&logo=meta&logoColor=000000" alt="Groq" />
<img src="https://img.shields.io/badge/Rounds-13_in_3_stages-9B5DE5?style=for-the-badge&labelColor=000000" alt="13 rounds" />

</div>

---

## ✨ できること

| 機能 | 内容 |
|---|---|
| 🎮 6タイトル対応 | VALORANT · PUBG · Overwatch 2 · League of Legends · Apex Legends · CS2 |
| 🎯 11種類のチート | エイムボット · ウォールハック · トリガーボット · ノーリコイル · スクリプト · スピードハック · スピンボット · レーダー · ラピッドファイア · アンチボット · ルーティングボット |
| 🧠 3段階のアンサンブル | 種類別の一次分析 → 相互検証の二次 → 最終判定2回、**合計13ラウンド** |
| 🖼️ 実際のフレーム分析 | 動画から6枚を切り出し、画像そのものをモデルに渡す |
| ⏱️ タイムスタンプ付きレポート | 怪しい場面を `0:00` 形式で表示し、押すとその位置へ移動 |
| 🔒 キーはブラウザだけに | Groq API キーはブラウザから Groq へのみ送られ、どのサーバーにも保存されません |
| 🎚️ 感度・深さの調整 | 確率 40% / 60% / 75% の基準を選択、分析の深さは shallow / deep |

---

## 🧠 しくみ

サーバーのない**単一 HTML ファイル**です。動画はアップロードされず、ブラウザがフレームだけを抜き出して Groq API に送ります。

```mermaid
flowchart TD
    A["動画ファイルを選択 (mp4/webm)"] --> B["video 要素に読み込む<br/>再生せず seek だけを使う"]
    B --> C["captureFrames: 6枚<br/>640x360 JPEG"]
    C --> D["場面の種類を分類<br/>ロビー / ゲーム / カットシーン"]
    D --> E{"実際のゲーム場面か?"}
    E -->|"いいえ"| F["場面の不一致を案内して終了"]
    E -->|"はい"| G["一次 · 種類別に5ラウンド"]
    G --> H["エイムボット · トリガー"]
    G --> I["ウォールハック · ESP · レーダー"]
    G --> J["ノーリコイル · ラピッドファイア"]
    G --> K["スピードハック · スピンボット"]
    G --> L["スクリプト · マクロ · ルーティング"]
    H --> M["二次 · 相互検証4ラウンド"]
    I --> M
    J --> M
    K --> M
    L --> M
    M --> N["誤検出の除去"]
    M --> O["正常なプレイヤーパターンとの比較"]
    M --> P["チート動画パターンとの照合"]
    M --> Q["根拠のない数値の削除"]
    N --> R["三次 · 最終判定1回目"]
    O --> R
    P --> R
    Q --> R
    R --> S["最終判定2回目<br/>一貫性の二重検証"]
    S --> T["加重アンサンブル<br/>一次×1 · 二次×2 · 最終1×4 · 最終2×5"]
    T --> U["一貫性の補正ルールを適用"]
    U --> V["レポート描画<br/>判定 · 確率 · 種類別 % · タイムライン"]
```

### 13ラウンドが必要な理由

1回の判断は揺らぎます。HackScan は同じ動画に対して**役割の異なる審査員を何度も立て、その結果を加重平均**します。

| 段階 | ラウンド | 役割 |
|---|---|---|
| 一次 | 5 | 1種類だけに集中して見る (エイムボットだけ、ウォールハックだけ …) |
| 二次 | 4 | 一次の結果に**反論する** (誤検出の除去、正常パターンとの比較、チート動画との照合、根拠のない数値の削除) |
| 三次 | 2 | 全体を総合して判定文を書き、2回目の判定で一貫性を確認する |

アンサンブルの重みは `一次 ×1 · 二次 ×2 · 最終1 ×4 · 最終2 ×5` です。最終判定に近いほど信頼を重く置きます。

### 判定が覆らないようにする補正ルール

加重平均の確率と多数決の判定が食い違うと、次のルールが結果を合わせ直します。

- 確率75%以上なのに判定が `safe` → `warning` に上げる
- 確率35%未満なのに判定が `danger` → `warning` に下げる
- 確率20%未満 → 無条件で `safe`

怪しい場面は最終判定2回のイベントを合わせ、**10秒以内の重複を除去**して確率の高いものを最大12件まで表示します。

---

## 🗂️ 構成

```text
HackScan/
├── index.html   # UI · フレーム取得 · 13ラウンドのプロンプト · アンサンブル · レポート描画 (全ロジック)
└── README.md
```

---

## 🚀 使い方

1. <https://bigad2007.github.io/HackScan/> を開きます。(インストール不要)
2. ゲームを選び、動画ファイルをドラッグ＆ドロップします。
3. [Groq Console](https://console.groq.com/keys) で**無料 API キー**を発行して貼り付けます。
4. 感度・視点 (POV)・分析の深さを決めて**分析開始**を押します。
5. 終わると判定バッジ、種類別の疑わしさ、タイムラインのイベントを確認できます。イベントを押すと動画がその位置へ移動します。

> ローカルで開いても動きます。ただし `file://` で開くと一部のブラウザでクリップボードや動画 seek が制限されるため、簡単な静的サーバー (`python3 -m http.server`) をおすすめします。

---

## ⚠️ 知っておくこと

- このツールは **LLM の視覚判断**に依存しています。最終判定は参考資料であり、制裁の根拠にはできません。
- 動画から6枚だけをサンプリングするため、怪しい場面がその6枚の間にあれば見逃すことがあります。
- 13ラウンドを順に呼ぶので分析に数十秒かかり、Groq 無料枠の毎分リクエスト制限にかかると一部のラウンドが失敗します。その場合は失敗したラウンドを0%として残りでアンサンブルします。
- API キーはブラウザの外に出ません。共用 PC では使用後にキーを消してください。

---

## 📄 ライセンス & 免責

- 著作権は **비가드 (Bigad)** にあります。
- このプロジェクトは**教育および研究目的**です。ゲームの利用規約と各プラットフォームのポリシーを守る範囲で使ってください。
- AI の判定結果による誤解や紛争について、制作者は責任を負いません。

---

<div align="center">

### 🔗 作った人

<a href="https://www.youtube.com/@Bigad2007"><img src="https://img.shields.io/badge/YouTube-FF0033?style=for-the-badge&logo=youtube&logoColor=FFFFFF" alt="YouTube" /></a>
<a href="https://discord.gg/bE5fAxyNWj"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=FFFFFF" alt="Discord" /></a>

<sub>© 2026 <b>Bigad</b> (비가드)</sub>

</div>
