<div align="center">

<p><a href="README.md">English</a> · <a href="README.ko.md">한국어</a> · <a href="README.ja.md">日本語</a> · <b>中文</b></p>

<img src="https://capsule-render.vercel.app/api?type=rect&height=150&color=0:000000,50:0d0221,100:000000&text=HACKSCAN&fontSize=56&fontColor=00F5D4&desc=AI%20%E6%B8%B8%E6%88%8F%E4%BD%9C%E5%BC%8A%E6%A3%80%E6%B5%8B%20%C2%B7%2011%20%E7%A7%8D%20%C2%B7%2013%20%E8%BD%AE%E9%9B%86%E6%88%90&descAlignY=73&descSize=15&stroke=9B5DE5&strokeWidth=1" alt="HACKSCAN" width="100%" />

# 🔍 HackScan

**上传一段视频，AI 分析 11 种作弊类型，用时间戳指出可疑画面。**

<a href="https://bigad2007.github.io/HackScan/"><img src="https://img.shields.io/badge/OPEN_THE_APP-00F5D4?style=for-the-badge&logo=googlechrome&logoColor=000000" alt="Live demo" /></a>
<img src="https://img.shields.io/badge/HTML-9B5DE5?style=for-the-badge&logo=html5&logoColor=000000" alt="HTML" />
<img src="https://img.shields.io/badge/Groq_LLM-00F5D4?style=for-the-badge&logo=meta&logoColor=000000" alt="Groq" />
<img src="https://img.shields.io/badge/Rounds-13_in_3_stages-9B5DE5?style=for-the-badge&labelColor=000000" alt="13 rounds" />

</div>

---

## ✨ 功能

| 功能 | 说明 |
|---|---|
| 🎮 支持 6 款游戏 | VALORANT · PUBG · Overwatch 2 · League of Legends · Apex Legends · CS2 |
| 🎯 11 种作弊 | 自瞄 · 透视 · 扳机 · 无后坐 · 脚本 · 加速 · 旋转 · 雷达 · 连发 · 反机器人 · 自动拾取 |
| 🧠 三阶段集成 | 按类型初判 → 交叉复核二判 → 两次最终判定，**共 13 轮** |
| 🖼️ 真实帧分析 | 从视频截取 6 帧，把图片本身交给模型 |
| ⏱️ 带时间戳的报告 | 可疑画面以 `0:00` 显示，点击即跳到该处 |
| 🔒 密钥只在浏览器 | Groq API 密钥只从浏览器发往 Groq，任何服务器都不保存 |
| 🎚️ 灵敏度与深度 | 可选 40% / 60% / 75% 概率阈值，分析深度 shallow / deep |

---

## 🧠 工作原理

这是一个**没有服务器的单 HTML 文件**。视频不会上传，浏览器只抽取帧并发送给 Groq API。

```mermaid
flowchart TD
    A["选择视频文件（mp4/webm）"] --> B["加载到 video 元素<br/>不播放，只做 seek"]
    B --> C["captureFrames: 6 帧<br/>640x360 JPEG"]
    C --> D["场景分类<br/>大厅 / 游戏 / 过场"]
    D --> E{"是真实游戏画面?"}
    E -->|"否"| F["提示画面不符并结束"]
    E -->|"是"| G["一判 · 按类型 5 轮"]
    G --> H["自瞄 · 扳机"]
    G --> I["透视 · ESP · 雷达"]
    G --> J["无后坐 · 连发"]
    G --> K["加速 · 旋转"]
    G --> L["脚本 · 宏 · 自动拾取"]
    H --> M["二判 · 交叉复核 4 轮"]
    I --> M
    J --> M
    K --> M
    L --> M
    M --> N["剔除误报"]
    M --> O["对比正常玩家模式"]
    M --> P["对比已知作弊视频特征"]
    M --> Q["删除无依据的数值"]
    N --> R["三判 · 第一次最终判定"]
    O --> R
    P --> R
    Q --> R
    R --> S["第二次最终判定<br/>一致性双重验证"]
    S --> T["加权集成<br/>一判×1 · 二判×2 · 终判1×4 · 终判2×5"]
    T --> U["应用一致性修正规则"]
    U --> V["渲染报告<br/>判定 · 概率 · 各类型 % · 时间线"]
```

### 为什么需要 13 轮

单次判断会摇摆。HackScan 对同一段视频**安排多位角色不同的评审**，再对结果做加权平均。

| 阶段 | 轮数 | 角色 |
|---|---|---|
| 一判 | 5 | 只专注一种类型（只看自瞄、只看透视……） |
| 二判 | 4 | **反驳**一判的结果（剔除误报、对比正常模式、比对作弊视频、删除无依据数值） |
| 三判 | 2 | 综合写出判定，再用第二次判定确认一致性 |

集成权重为 `一判 ×1 · 二判 ×2 · 终判1 ×4 · 终判2 ×5`，越接近最终判定权重越高。

### 防止判定反复的修正规则

当加权概率与多数判定不一致时，以下规则会把结果拉回一致。

- 概率 75% 以上但判定为 `safe` → 提升为 `warning`
- 概率低于 35% 但判定为 `danger` → 降为 `warning`
- 概率低于 20% → 一律 `safe`

可疑画面会合并两次最终判定的事件，**去掉 10 秒内的重复**，保留概率更高的，最多显示 12 个。

---

## 🗂️ 结构

```text
HackScan/
├── index.html   # UI · 帧截取 · 13 轮提示词 · 集成 · 报告渲染（全部逻辑）
└── README.md
```

---

## 🚀 使用方法

1. 打开 <https://bigad2007.github.io/HackScan/>（无需安装）。
2. 选择游戏并拖入视频文件。
3. 在 [Groq Console](https://console.groq.com/keys) 申请**免费 API 密钥**并粘贴。
4. 设定灵敏度、视角（POV）、分析深度，然后按**开始分析**。
5. 结束后查看判定徽章、各类型可疑概率和时间线事件。点击事件会把视频跳到该处。

> 也可以在本地打开。但用 `file://` 打开时部分浏览器会限制剪贴板和视频 seek，建议用简单的静态服务器（`python3 -m http.server`）。

---

## ⚠️ 需要知道的

- 本工具依赖 **LLM 的视觉判断**。最终判定只是参考资料，不能作为处罚依据。
- 只采样 6 帧，可疑画面若出现在这 6 帧之间就可能漏掉。
- 13 轮是顺序调用，分析需要几十秒；触及 Groq 免费额度每分钟请求上限时，部分轮次会失败。此时失败的轮次记为 0%，其余照常集成。
- API 密钥不会离开浏览器。在公用电脑上用完请清除。

---

## 📄 许可与免责

- 版权归 **비가드 (Bigad)** 所有。
- 本项目用于**教学与研究目的**，请在遵守游戏服务条款和各平台政策的范围内使用。
- 因 AI 判定结果引起的误解或纠纷，作者不承担责任。

---

<div align="center">

### 🔗 作者

<a href="https://www.youtube.com/@Bigad2007"><img src="https://img.shields.io/badge/YouTube-FF0033?style=for-the-badge&logo=youtube&logoColor=FFFFFF" alt="YouTube" /></a>
<a href="https://discord.gg/bE5fAxyNWj"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=FFFFFF" alt="Discord" /></a>

<sub>© 2026 <b>Bigad</b> (비가드)</sub>

</div>
