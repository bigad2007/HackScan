<div align="center">

<p><a href="README.md">English</a> · <b>한국어</b> · <a href="README.ja.md">日本語</a> · <a href="README.zh.md">中文</a></p>

<img src="https://capsule-render.vercel.app/api?type=rect&height=150&color=0:000000,50:0d0221,100:000000&text=HACKSCAN&fontSize=56&fontColor=00F5D4&desc=AI%20%EA%B2%8C%EC%9E%84%20%ED%95%B5%20%EA%B0%90%EC%A7%80%20%C2%B7%2011%EC%A2%85%20%C2%B7%2013%EB%9D%BC%EC%9A%B4%EB%93%9C%20%EC%95%99%EC%83%81%EB%B8%94&descAlignY=73&descSize=15&stroke=9B5DE5&strokeWidth=1" alt="HACKSCAN" width="100%" />

# 🔍 HackScan

**영상 하나만 올리면, AI가 11가지 핵 유형을 분석해 의심 장면을 타임스탬프로 짚어줍니다.**

<a href="https://bigad2007.github.io/HackScan/"><img src="https://img.shields.io/badge/바로_사용하기-00F5D4?style=for-the-badge&logo=googlechrome&logoColor=000000" alt="Live demo" /></a>
<img src="https://img.shields.io/badge/HTML-9B5DE5?style=for-the-badge&logo=html5&logoColor=000000" alt="HTML" />
<img src="https://img.shields.io/badge/Groq_LLM-00F5D4?style=for-the-badge&logo=meta&logoColor=000000" alt="Groq" />
<img src="https://img.shields.io/badge/Phase-3단계_13라운드-9B5DE5?style=for-the-badge&labelColor=000000" alt="13 rounds" />

</div>

---

## ✨ 핵심 기능

| 기능 | 설명 |
|---|---|
| 🎮 6개 게임 지원 | 발로란트 · 배틀그라운드 · 오버워치 2 · 리그 오브 레전드 · 에이펙스 레전드 · CS2 |
| 🎯 11가지 핵 유형 | 에임봇 · 월핵 · 트리거 · 노리코일 · 스크립트 · 스피드핵 · 스핀봇 · 레이더 · 래피드파이어 · 안티봇 · 루팅봇 |
| 🧠 3단계 앙상블 | 유형별 1차 분석 → 교차 검증 2차 → 최종 판정 2회, **총 13라운드** |
| 🖼️ 실제 프레임 분석 | 영상에서 6장을 캡처해 이미지 그대로 모델에 전달 |
| ⏱️ 타임스탬프 리포트 | 의심 장면을 `0:00` 형식으로 표시하고, 클릭하면 그 지점으로 이동 |
| 🔒 키는 브라우저에만 | Groq API 키는 브라우저에서 Groq로만 전송되며 어떤 서버에도 저장되지 않습니다 |
| 🎚️ 민감도 · 깊이 조절 | 확률 40% / 60% / 75% 기준 선택, 분석 깊이 shallow / deep |

---

## 🧠 작동 원리

서버가 없는 **단일 HTML 파일**입니다. 영상은 업로드되지 않고, 브라우저가 프레임만 뽑아 Groq API로 보냅니다.

```mermaid
flowchart TD
    A["영상 파일 선택 (mp4/webm)"] --> B["video 엘리먼트로 로드<br/>재생 없이 seek 만 사용"]
    B --> C["captureFrames: 6장<br/>640x360 JPEG"]
    C --> D["장면 유형 분류<br/>로비 / 게임 / 컷신"]
    D --> E{"실제 게임 장면인가?"}
    E -->|"아니오"| F["장면 불일치 안내 후 종료"]
    E -->|"예"| G["1차 · 유형별 5라운드"]
    G --> H["에임봇 · 트리거"]
    G --> I["월핵 · ESP · 레이더"]
    G --> J["노리코일 · 래피드파이어"]
    G --> K["스피드핵 · 스핀봇"]
    G --> L["스크립트 · 매크로 · 루팅봇"]
    H --> M["2차 · 교차 검증 4라운드"]
    I --> M
    J --> M
    K --> M
    L --> M
    M --> N["오탐 제거"]
    M --> O["정상 플레이어 패턴 비교"]
    M --> P["핵 영상 패턴 대조"]
    M --> Q["근거 없는 수치 삭제"]
    N --> R["3차 · 최종 판정 1차"]
    O --> R
    P --> R
    Q --> R
    R --> S["최종 판정 2차<br/>일관성 이중 검증"]
    S --> T["가중 앙상블<br/>1차×1 · 2차×2 · 최종1×4 · 최종2×5"]
    T --> U["일관성 보정 규칙 적용"]
    U --> V["리포트 렌더링<br/>판정 · 확률 · 유형별 % · 타임라인"]
```

### 13라운드가 필요한 이유

한 번의 판단은 흔들립니다. HackScan은 같은 영상에 대해 **서로 다른 역할의 심사관을 여러 번 세우고, 그 결과를 가중 평균**합니다.

| 단계 | 라운드 | 역할 |
|---|---|---|
| 1차 | 5 | 유형 하나씩만 집중해서 본다 (에임봇만, 월핵만 …) |
| 2차 | 4 | 1차 결과를 **반박**한다 (오탐 제거, 정상 패턴 비교, 핵 영상 대조, 근거 없는 수치 삭제) |
| 3차 | 2 | 전체를 종합해 판정문을 쓰고, 두 번째 판정으로 일관성을 확인한다 |

앙상블 가중치는 `1차 ×1 · 2차 ×2 · 최종1 ×4 · 최종2 ×5`입니다. 최종 판정에 가까울수록 신뢰를 더 둡니다.

### 판정이 뒤집히지 않게 하는 보정 규칙

가중 평균 확률과 다수결 판정이 어긋나면, 아래 규칙이 결과를 다시 맞춥니다.

- 확률 75% 이상인데 판정이 `safe` → `warning`으로 올림
- 확률 35% 미만인데 판정이 `danger` → `warning`으로 내림
- 확률 20% 미만 → 무조건 `safe`

의심 장면은 최종 판정 2회의 이벤트를 합쳐 **10초 이내 중복을 제거**하고, 확률이 높은 쪽을 남겨 최대 12개까지 보여줍니다.

---

## 🗂️ 구조

```text
HackScan/
├── index.html   # UI · 프레임 캡처 · 13라운드 프롬프트 · 앙상블 · 리포트 렌더링 (전체 로직)
└── README.md
```

---

## 🚀 사용법

1. <https://bigad2007.github.io/HackScan/> 에 접속합니다. (설치 없음)
2. 게임을 고르고 영상 파일을 끌어다 놓습니다.
3. [Groq Console](https://console.groq.com/keys)에서 **무료 API 키**를 발급해 붙여넣습니다.
4. 민감도 · 시점(POV) · 분석 깊이를 정하고 **분석 시작**을 누릅니다.
5. 끝나면 판정 배지, 유형별 의심 확률, 타임라인 이벤트를 확인합니다. 이벤트를 누르면 영상이 그 지점으로 이동합니다.

> 로컬에서 열어도 됩니다. 다만 `file://`로 열면 일부 브라우저에서 클립보드·영상 seek 동작이 제한될 수 있어, 간단한 정적 서버(`python3 -m http.server`)를 권장합니다.

---

## ⚠️ 알아둘 점

- 이 도구는 **LLM의 시각 판단**에 의존합니다. 최종 판정은 참고 자료이며, 제재의 근거로 삼을 수 없습니다.
- 영상 6장만 샘플링하므로, 의심 장면이 그 6장 사이에 있으면 놓칠 수 있습니다.
- 13라운드를 순차 호출하므로 분석에 수십 초가 걸리고, Groq 무료 티어의 분당 요청 제한에 걸리면 일부 라운드가 실패합니다. 이때는 실패한 라운드를 0%로 두고 나머지로 앙상블합니다.
- API 키는 브라우저 밖으로 나가지 않습니다. 공용 PC에서는 사용 후 키를 지우세요.

---

## 📄 라이선스 & 면책

- 저작권은 **비가드(Bigad)** 에게 있습니다.
- 이 프로젝트는 **교육 및 연구 목적**입니다. 게임 이용약관과 각 플랫폼 정책을 준수하는 범위에서 사용하세요.
- AI 판정 결과로 인한 오해·분쟁에 대해 제작자는 책임지지 않습니다.

---

<div align="center">

### 🔗 만든 사람

<a href="https://www.youtube.com/@Bigad2007"><img src="https://img.shields.io/badge/YouTube-FF0033?style=for-the-badge&logo=youtube&logoColor=FFFFFF" alt="YouTube" /></a>
<a href="https://discord.gg/bE5fAxyNWj"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=FFFFFF" alt="Discord" /></a>

<sub>© 2026 <b>Bigad</b> (비가드)</sub>

</div>
