<div align="center">

<p><b>English</b> · <a href="README.ko.md">한국어</a> · <a href="README.ja.md">日本語</a> · <a href="README.zh.md">中文</a></p>

<img src="https://capsule-render.vercel.app/api?type=rect&height=150&color=0:000000,50:0d0221,100:000000&text=HACKSCAN&fontSize=56&fontColor=00F5D4&desc=AI%20game%20cheat%20detection%20%C2%B7%2011%20types%20%C2%B7%2013-round%20ensemble&descAlignY=73&descSize=15&stroke=9B5DE5&strokeWidth=1" alt="HACKSCAN" width="100%" />

# 🔍 HackScan

**Upload one clip and AI analyses 11 kinds of cheats, pointing at the suspicious moments by timestamp.**

<a href="https://bigad2007.github.io/HackScan/"><img src="https://img.shields.io/badge/OPEN_THE_APP-00F5D4?style=for-the-badge&logo=googlechrome&logoColor=000000" alt="Live demo" /></a>
<img src="https://img.shields.io/badge/HTML-9B5DE5?style=for-the-badge&logo=html5&logoColor=000000" alt="HTML" />
<img src="https://img.shields.io/badge/Groq_LLM-00F5D4?style=for-the-badge&logo=meta&logoColor=000000" alt="Groq" />
<img src="https://img.shields.io/badge/Rounds-13_in_3_stages-9B5DE5?style=for-the-badge&labelColor=000000" alt="13 rounds" />

</div>

---

## ✨ What it does

| Feature | Detail |
|---|---|
| 🎮 Six games | VALORANT · PUBG · Overwatch 2 · League of Legends · Apex Legends · CS2 |
| 🎯 Eleven cheat types | Aimbot · wallhack · triggerbot · no-recoil · script · speedhack · spinbot · radar · rapid fire · anti-bot · looting bot |
| 🧠 Three-stage ensemble | Per-type first pass → cross-examination second pass → two final verdicts, **13 rounds in total** |
| 🖼️ Real frame analysis | Captures six frames from the video and sends the images themselves to the model |
| ⏱️ Timestamped report | Suspicious moments shown as `0:00`; clicking one seeks there |
| 🔒 Key stays in the browser | The Groq API key goes only from the browser to Groq; no server stores it |
| 🎚️ Sensitivity and depth | Probability thresholds of 40% / 60% / 75%, analysis depth shallow / deep |

---

## 🧠 How it works

It is a **single HTML file with no server**. The video is never uploaded; the browser extracts frames and sends only those to the Groq API.

```mermaid
flowchart TD
    A["Choose a video file (mp4/webm)"] --> B["Load into a video element<br/>seek only, no playback"]
    B --> C["captureFrames: 6 frames<br/>640x360 JPEG"]
    C --> D["Classify the scene<br/>lobby / gameplay / cutscene"]
    D --> E{"Real gameplay?"}
    E -->|"no"| F["Explain the mismatch and stop"]
    E -->|"yes"| G["Pass 1 · five per-type rounds"]
    G --> H["Aimbot · triggerbot"]
    G --> I["Wallhack · ESP · radar"]
    G --> J["No-recoil · rapid fire"]
    G --> K["Speedhack · spinbot"]
    G --> L["Script · macro · looting bot"]
    H --> M["Pass 2 · four cross-examination rounds"]
    I --> M
    J --> M
    K --> M
    L --> M
    M --> N["Remove false positives"]
    M --> O["Compare with normal player patterns"]
    M --> P["Match against known cheat footage"]
    M --> Q["Drop unsupported numbers"]
    N --> R["Pass 3 · first verdict"]
    O --> R
    P --> R
    Q --> R
    R --> S["Second verdict<br/>double-check consistency"]
    S --> T["Weighted ensemble<br/>P1×1 · P2×2 · F1×4 · F2×5"]
    T --> U["Apply the consistency rules"]
    U --> V["Render the report<br/>verdict · probability · per-type % · timeline"]
```

### Why 13 rounds

A single judgement wobbles. HackScan puts **several examiners with different roles** on the same clip and takes a weighted average of their results.

| Stage | Rounds | Role |
|---|---|---|
| First pass | 5 | Look at one type only (aimbot only, wallhack only, …) |
| Second pass | 4 | **Argue against** the first pass (remove false positives, compare normal patterns, match cheat footage, drop unsupported numbers) |
| Third pass | 2 | Write an overall verdict, then confirm consistency with a second verdict |

The ensemble weights are `pass 1 ×1 · pass 2 ×2 · final 1 ×4 · final 2 ×5`. The closer a judgement is to the end, the more it is trusted.

### Rules that keep the verdict from flipping

When the weighted probability and the majority verdict disagree, these rules bring the result back in line.

- Probability 75% or more but verdict `safe` → raised to `warning`
- Probability under 35% but verdict `danger` → lowered to `warning`
- Probability under 20% → always `safe`

Suspicious moments from the two final verdicts are merged, **events within 10 seconds are deduplicated**, and up to 12 of the highest-probability ones are shown.

---

## 🗂️ Structure

```text
HackScan/
├── index.html   # UI · frame capture · 13-round prompts · ensemble · report rendering (all of it)
└── README.md
```

---

## 🚀 Usage

1. Open <https://bigad2007.github.io/HackScan/>. (Nothing to install.)
2. Pick the game and drop in a video file.
3. Issue a **free API key** at [Groq Console](https://console.groq.com/keys) and paste it.
4. Choose sensitivity, point of view and analysis depth, then press **start analysis**.
5. When it finishes, read the verdict badge, per-type suspicion probabilities and timeline events. Clicking an event seeks the video there.

> It also opens locally. Through `file://` some browsers restrict clipboard and video seeking, so a simple static server (`python3 -m http.server`) is recommended.

---

## ⚠️ Things to know

- The tool depends on **an LLM's visual judgement**. The verdict is reference material and cannot be grounds for a sanction.
- Only six frames are sampled, so a suspicious moment between them can be missed.
- It calls 13 rounds in sequence, so analysis takes tens of seconds, and Groq's free-tier per-minute limit can make some rounds fail. Failed rounds count as 0% and the rest are ensembled.
- The API key never leaves the browser. On a shared PC, clear it after use.

---

## 📄 Licence & disclaimer

- Copyright belongs to **비가드 (Bigad)**.
- This project is for **educational and research purposes**. Use it within the game's terms of service and each platform's policy.
- The author is not responsible for misunderstandings or disputes arising from AI verdicts.

---

<div align="center">

### 🔗 Built by

<a href="https://www.youtube.com/@Bigad2007"><img src="https://img.shields.io/badge/YouTube-FF0033?style=for-the-badge&logo=youtube&logoColor=FFFFFF" alt="YouTube" /></a>
<a href="https://discord.gg/bE5fAxyNWj"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=FFFFFF" alt="Discord" /></a>

<sub>© 2026 <b>Bigad</b> (비가드)</sub>

</div>
