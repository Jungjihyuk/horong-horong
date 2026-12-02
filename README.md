<div align="center">

# 호롱호롱 (HorongHorong)

**Horong** — *the little vessel that holds the flame in your menu bar.*

호롱은 작은 불빛을 담아 꺼지지 않게 지키는 그릇입니다. <br>
그 불빛은 희망이자 열망이며, $\color{#D97706}{\textbf{몰입}}$과 목표를 상징합니다. <br>
호롱이 그 빛을 모아 오래 머물게 하듯, 이 앱은 흩어진 $\color{#D97706}{\textbf{몰입}}$을 이어 붙잡고, $\color{#D97706}{\textbf{관심사}}$를 한곳에 $\color{#D97706}{\textbf{모으며}}$, 작은 실험이 시작될 수 있는 $\color{#D97706}{\textbf{환경}}$을 만듭니다.

<img src="./Assets/intro/yagyong_jeong4.png" alt="HorongHorong" width="450"/>

<br />

[![Platform](https://img.shields.io/badge/platform-macOS%2014.0%2B-blue)](#요구-사항)
[![Swift](https://img.shields.io/badge/Swift-6.0-orange?logo=swift)](https://swift.org)
[![License: Apache 2.0](https://img.shields.io/badge/license-Apache%202.0-blue)](LICENSE)
[![Assets: All Rights Reserved](https://img.shields.io/badge/assets-All%20Rights%20Reserved-red)](Assets/LICENSE)
[![Release](https://img.shields.io/github/v/release/Jungjihyuk/horong-horong?style=flat)](https://github.com/Jungjihyuk/horong-horong/releases)
[![Stars](https://img.shields.io/github/stars/Jungjihyuk/horong-horong?style=flat&logo=github)](https://github.com/Jungjihyuk/horong-horong)

<sub>한국어</sub> · <sub><a href="README.en.md">English</a></sub>

</div>

> [!IMPORTANT]
> **호롱호롱은 이제 Lantern입니다.** 새 버전은 [Releases](https://github.com/Jungjihyuk/horong-horong/releases/latest)에서 `Lantern-<버전>.dmg`로 받을 수 있습니다.
> 호롱호롱 0.3.3 이하는 앱 안의 업데이트로 넘어올 수 없으니 DMG로 새로 설치해 주세요. 호롱호롱을 종료한 뒤 Lantern을 처음 실행하면 기록과 설정을 자동으로 가져옵니다.

---


<div align="center">

> *작은 등불 하나로 — 몰입을 비추고, 관심사를 모으고, 작은 실험을 켭니다.*

<br />

<a href="https://github.com/Jungjihyuk/horong-horong/releases/latest"><strong>📥 최신 릴리스 다운로드</strong></a>
 · 
<a href="#b-소스에서-빌드"><strong>소스에서 빌드하기</strong></a>

<sub>정식 릴리스 준비 중입니다. 지금은 소스 빌드를 기준으로 먼저 사용해볼 수 있습니다.</sub>

</div>

<br>

**호롱호롱**은 macOS 메뉴바에 상주하는 다목적 생산성 앱입니다. <br>
`포모도로 타이머`, `기록 허브`, `성취 목표 관리`, `앱 사용 추적`, `뉴스 큐레이션`, `AI Agent 실험`까지 <br>
흩어져 있던 도구들을 하나의 메뉴바 아이콘으로 모았습니다.

현재 앱은 한국어 UI를 기준으로 개발 중이며, 사용 데이터와 메모, 목표, 통계 캐시는 로컬 SwiftData 저장소에 보관됩니다. 뉴스와 Agent 기능은 사용자가 직접 설치한 CLI 도구를 호출합니다.

### 왜 만들었나

- **흩어진 $\color{#D97706}{\textbf{몰입}}$ 을 이어 붙이려고** — 타이머, 사용 시간 추적, 메모, 뉴스 리더를 다른 앱으로 옮겨다니다 보면 작업의 결이 자꾸 끊기곤 합니다. 메뉴바라는 가장 가벼운 표면 위에 도구들이 같은 자리에 머물도록 해, 흐름을 자르지 않고 곧바로 다시 집중으로 돌아갈 수 있게 했습니다.
- **$\color{#D97706}{\textbf{관심사}}$ 를 빠르게 모으려고** — 보고 싶은 영상 · 기사 · 트렌드는 쌓일수록 무거워집니다. 흩어진 소스를 자동으로 수집하고 LLM이 카테고리별로 분류 · 요약해, 관심사가 한 화면 안에 가만히 모이도록 했습니다.
- **작은 실험이 시작될 $\color{#D97706}{\textbf{환경}}$ 을 마련하려고** — 좋은 정보를 봐도 *직접 만들어보는* 단계로 넘어가는 장벽은 늘 큽니다. AI Agent CLI를 한 번의 호출로 계획 → 실행까지 이어지게 해, 소비에서 창작으로 가는 다리를 짧게 했습니다. 메모는 목표로, 목표는 비전과 페르소나로 이어지도록 성취 흐름을 시각화해 오늘의 일이 더 큰 방향과 연결되게 했습니다. 데이터는 모두 로컬(SwiftData)에 저장되고 AI 호출도 사용자가 설치한 CLI를 통해 이뤄지기에, 외부 의존 없이 가볍게 시작할 수 있습니다.

## 한눈에 보기

<table>
<tr>
<td align="center" width="60%">
<img src="./Assets/overview/menubar.png" alt="메뉴바에서 열리는 호롱호롱 팝오버" width="380" />
<br />
<sub>메뉴바 아이콘을 클릭하면 타이머, 메모, 성취, 통계, 뉴스, Agent, 설정을 한 곳에서 열 수 있습니다.</sub>
</td>
<td align="center" width="40%">
<img src="./Assets/overview/app-icon.png" alt="호롱호롱 앱 아이콘" width="150" />
<br />
<sub>호롱호롱 앱 아이콘</sub>
</td>
</tr>
</table>

## 📌 특징

<table>
<tr>
<td width="45%" valign="middle">

### 🕐 포모도로 타이머
프리셋(50/5, 100/10, 커스텀)으로 집중·휴식 사이클을 관리합니다. 집중 카테고리를 선택하면 완료된 세션이 통계에 함께 기록되고, 메뉴바는 설정한 라벨/시간 형식에 맞춰 남은 시간을 표시합니다. 완료 시 시스템 알림과 플로팅 토스트가 함께 뜹니다.

</td>
<td width="55%" align="center">
<img src="./Assets/features/popover-timer.png" alt="타이머" width="280" />
</td>
</tr>

<tr>
<td width="45%" valign="middle">

### 📝 기록 허브
글로벌 단축키로 어느 앱에서든 퀵 메모와 할 일을 즉시 기록하고, 전체 기록 창에서 **Quick Note · Diary · Todo · Knowledge · Works · References**를 한곳에 관리합니다. 일기는 수면 시간과 하루 여러 시점의 감정을 함께 남겨 달력·감정 타임라인에서 돌아볼 수 있습니다. Knowledge와 Works는 Obsidian 보관함의 마크다운 파일을 폴더 트리로 탐색하고 읽기·편집하며, Todo는 자연어 날짜·시간 입력, 일정 배치, 미리알림 연결을 지원합니다. References에는 링크와 스티키 노트를 모아둘 수 있습니다.

</td>
<td width="55%" align="center">
<table>
<tr>
<td align="center" width="50%"><img src="./Assets/features/hub-memo-quick.png" alt="퀵 메모" width="190" /><br /><sub>Quick Note</sub></td>
<td align="center" width="50%"><img src="./Assets/features/hub-memo-diary.png" alt="일기와 감정 인사이트" width="190" /><br /><sub>Diary</sub></td>
</tr>
<tr>
<td align="center" width="50%"><img src="./Assets/features/hub-memo-todo.png" alt="할 일과 일정" width="190" /><br /><sub>Todo</sub></td>
<td align="center" width="50%"><img src="./Assets/features/hub-memo-knowledge.png" alt="지식 문서" width="190" /><br /><sub>Knowledge</sub></td>
</tr>
<tr>
<td align="center" width="50%"><img src="./Assets/features/hub-memo-works.png" alt="업무 문서" width="190" /><br /><sub>Works</sub></td>
<td align="center" width="50%"><img src="./Assets/features/hub-memo-refs.png" alt="레퍼런스 보관함" width="190" /><br /><sub>References</sub></td>
</tr>
</table>
</td>
</tr>

<tr>
<td width="45%" valign="middle">

### 📊 앱 사용 시간 통계
백그라운드에서 활성 앱을 실시간 추적해 카테고리별(업무 / 개발 / 공부 / 조사 / 기록 / 소통 / 엔터 / 기타)로 자동 집계합니다. 상세 보기에서는 일간·주간·월간 앱 사용량과 포모도로 집중 기록을 각각 분석합니다. 집중 통계는 카테고리별 시간, 요일별 몰입 흐름, 회고 상태를 보여주며 빠진 회고를 바로 작성할 수 있습니다. 일간 기록은 수동 추가·수정·삭제할 수 있고, 휴가 기간은 통계에서 별도로 표시됩니다.

</td>
<td width="55%" align="center">
<table>
<tr>
<td align="center" width="50%">
<img src="./Assets/features/popover-stats.png" alt="요약 통계" width="190" />
<sub>요약 통계</sub>
<br />
</td>
<td align="center" width="50%">
<img src="./Assets/features/stats-detail-daily.png" alt="일간 통계" width="190" />
<br />
<sub>일간</sub>
</td>
</tr>
<tr>
<td align="center" width="50%">
<img src="./Assets/features/stats-detail-weekly-warm.png" alt="주간 앱 사용 통계" width="190" />
<br />
<sub>주간</sub>
</td>
<td align="center" width="50%">
<img src="./Assets/features/stats-detail-focus-weekly.png" alt="주간 집중 통계" width="190" />
<br />
<sub>집중 통계</sub>
</td>
</tr>
</table>
</td>
</tr>

<tr>
<td width="45%" valign="middle">

### 📰 뉴스 큐레이션
YouTube 채널/재생목록 · Google News · 요즘IT 등에서 데이터를 수집해 LLM이 분류, 관련도 필터링, 랭킹, 요약을 수행합니다. `Codex`, `Claude`, `Antigravity`, `Opencode`, `Hermes`, `Ollama`를 지원하며 실행 단계와 예상 사용량을 확인할 수 있습니다. 생성된 마크다운 리포트는 검색 가능한 보관함에서 바로 읽거나 Finder·외부 편집기로 열 수 있고, 여러 리포트의 주제를 월간 타임라인으로 종합해 관심사의 흐름과 다음 탐색 주제를 제안합니다.

</td>
<td width="55%" align="center">
<table>
<tr>
<td align="center" width="40%"><img src="./Assets/features/popover-news.png" alt="뉴스 실행" width="160" /><br /><sub>뉴스 실행</sub></td>
<td align="center" width="60%"><img src="./Assets/features/news-report-archive.png" alt="뉴스 리포트 보관함" width="240" /><br /><sub>리포트 보관함</sub></td>
</tr>
<tr>
<td align="center" colspan="2"><img src="./Assets/features/news-timeline.png" alt="뉴스 월간 타임라인" width="400" /><br /><sub>월간 타임라인</sub></td>
</tr>
</table>
</td>
</tr>

<tr>
<td width="45%" valign="middle">

### ⚡ AI Agent 실험
`Codex` / `Claude` / `Antigravity` / `Opencode` / `Hermes` CLI를 호출해 N일치 실험 계획을 생성하고, 가장 최근 계획에서 오늘 날짜 섹션만 골라 즉시 실행할 수 있습니다. Agent 탭에는 설정에서 고른 빠른 선택 Agent 3개를 표시하고, 기본 Agent는 5가지 Provider 중에서 선택할 수 있습니다. 실험 루트 폴더 아래 `ideas`와 `outputs`를 자동으로 나눠 사용합니다.

</td>
<td width="55%" align="center">
<img src="./Assets/features/popover-agent.png" alt="Agent" width="280" />
</td>
</tr>

<tr>
<td width="45%" valign="middle">

### ⚙️ 설정 창 / 카테고리 매핑
별도 설정 창에서 일반, 외관, 타이머, 단축키, 카테고리 매핑, 통계, 뉴스, AI Agent, 성취, 루미롱, 메모, 데이터, 정보 페이지를 관리합니다. 설정 검색, 페이지별 기본값 복원, 라이트/다크 외관 모드, 팝오버 테마(따뜻한 등불 / 와인 랜턴 / 게임 픽셀), 앱별 카테고리 규칙, 자리 비움 임계값, 같이 쓰는 카테고리 쌍, 뉴스 소스와 관심사 키워드, 성취 추천 조건, 여정 깃발 개수, 데이터 경로를 조정할 수 있습니다.

성취 목표 추천은 **Apple 모델 / MLX / Ollama** 중에서 고를 수 있습니다. MLX와 Ollama 모델은 설정 화면에서 바로 내려받고 지울 수 있으며, 받는 동안 진행률과 남은 시간이 표시됩니다. 기기 메모리에 비해 큰 모델은 «메모리 부족»으로 표시해 미리 걸러줍니다.

</td>
<td width="55%" align="center">
<table>
<tr>
<td align="center" width="50%">
<img src="./Assets/features/settings-general.png" alt="설정" width="200" />
<br />
<sub>설정</sub>
</td>
<td align="center" width="50%">
<img src="./Assets/features/settings-achievement.png" alt="성취 추천 모델" width="200" />
<br />
<sub>추천 모델 관리</sub>
</td>
</tr>
</table>
<br />
<table>
<tr>
<td align="center" width="33%">
<img src="./Assets/features/popover-timer-warm-lantern.png" alt="따뜻한 등불 테마" width="130" />
<br />
<sub>따뜻한 등불</sub>
</td>
<td align="center" width="33%">
<img src="./Assets/features/popover-timer-wine-lantern.png" alt="와인 랜턴 테마" width="130" />
<br />
<sub>와인 랜턴</sub>
</td>
<td align="center" width="33%">
<img src="./Assets/features/popover-timer-game-pixel.png" alt="게임 픽셀 테마" width="130" />
<br />
<sub>게임 픽셀</sub>
</td>
</tr>
</table>
</td>
</tr>

<tr>
<td width="45%" valign="middle">

### 🎯 성취 목표 관리
두서없이 쌓인 메모와 할 일을 주간 목표로 묶고, 주간 목표는 다시 월간 목표와 페르소나·비전으로 연결합니다. Apple 온디바이스 모델·MLX·Ollama가 현재 기록을 바탕으로 목표를 추천하고, 적용 전 편집과 직접 입력도 지원합니다. 성취 타임라인에서 연결된 할 일을 요일별로 배치하고, 여정과 달성 기록에서 장기 방향과 완료 이력을 확인할 수 있습니다. 목표를 달성해 모은 포인트는 사용자가 만든 보상으로 교환할 수 있습니다.

</td>
<td width="55%" align="center">
<table>
<tr>
<td align="center" width="50%">
<img src="./Assets/features/achievement-detail-goal-ai-warm-lantern.png" alt="AI 목표 추천" width="190" />
<br />
<sub>AI 목표 추천</sub>
</td>
<td align="center" width="50%">
<img src="./Assets/features/achievement-detail-reward-warm-lantern.png" alt="포인트 보상" width="190" />
<br />
<sub>포인트 보상</sub>
</td>
</tr>
<tr>
<td align="center" width="50%">
<img src="./Assets/features/achievement-detail-journey.png" alt="여정" width="190" />
<br />
<sub>여정</sub>
</td>
<td align="center" width="50%">
<img src="./Assets/features/achievement-detail-records.png" alt="달성 기록" width="190" />
<br />
<sub>달성 기록</sub>
</td>
</tr>
</table>
</td>
</tr>

<tr>
<td width="45%" valign="middle">

### 🪔 루미롱 (AI 컴패니언)
화면 위를 돌아다니는 컴패니언에게 말을 걸어 오늘 무엇부터 할지 상의할 수 있습니다. 대화 모델은 **Apple 온디바이스 / MLX / Ollama** 중에서 고르며, MLX·Ollama 모델은 설정에서 직접 받고 지울 수 있습니다. 대화와 추론은 모두 이 기기 안에서 끝나고 외부로 나가지 않습니다. 정해진 시각이 지난 뒤 처음 나타날 때 오늘 일정을 하루 한 번 브리핑하고, 대화 중 마음에 드는 답은 메모로 바로 저장할 수 있습니다. 활동 영역을 사각형으로 지정해 돌아다닐 범위를 제한하거나, 포모도로 집중 중에는 자동으로 숨길 수 있습니다.

</td>
<td width="55%" align="center">
<table><tr>
<td align="center" width="50%"><img src="./Assets/features/companion-chat.png" alt="루미롱과 대화" width="180" /><br /><sub>온디바이스 대화</sub></td>
<td align="center" width="50%"><img src="./Assets/features/companion-schedule.png" alt="루미롱 일정 브리핑" width="180" /><br /><sub>오늘 일정 브리핑</sub></td>
</tr></table>
</td>
</tr>
</table>

---

## 🚀 설치 방법

두 가지 방법이 있습니다 — 그냥 빠르게 써보고 싶다면 **A. 다운로드해서 바로 사용**, 코드를 직접 빌드하거나 기여하고 싶다면 **B. 소스에서 빌드**.

### A. 다운로드해서 바로 사용

정식 릴리스 준비 중입니다. 릴리스가 생성되면 아래 링크에서 `.dmg` 또는 `.zip` 파일을 받을 수 있습니다.

[**📥 최신 릴리스 다운로드 →**](https://github.com/Jungjihyuk/horong-horong/releases/latest)

> ⚠️ **첫 실행 안내** — 호롱호롱은 아직 Apple Developer 코드 서명 / 공증(notarization)이 되어 있지 않습니다. 처음 실행하면 macOS가 *"확인되지 않은 개발자"* 또는 *"손상된 앱"* 경고를 띄울 수 있습니다. 그 경우:
> 1. **System Settings → Privacy & Security** 로 이동 → "그래도 열기" 클릭
> 2. 또는 터미널에서 한 번 실행:
>    ```bash
>    xattr -dr com.apple.quarantine /Applications/호롱호롱.app
>    ```

### B. 소스에서 빌드

직접 빌드하거나 코드에 기여하고 싶을 때.

#### 요구 사항
- macOS 14.0 이상
- Xcode 16.0 이상
- Swift 6.0
- UI 언어: 한국어
- 데이터 저장: SwiftData (로컬)
- [`xcodegen`](https://github.com/yonaskolb/XcodeGen) — `brew install xcodegen`
- Metal 툴체인 — `xcodebuild -downloadComponent MetalToolchain` *(컴패니언 MLX 대화가 Metal 커널을 컴파일합니다)*
- [`uv`](https://github.com/astral-sh/uv) — *(뉴스 기능 사용 시)* `brew install uv`
- Python 3 — *(뉴스 기능 사용 시)*
- LLM CLI 중 하나 이상
  - 뉴스: `codex`, `claude`, Antigravity(`agy`), `opencode`
  - Agent 실험: `codex`, `claude`, Antigravity(`agy`), `opencode`, `hermes`

<sub><font color="#6B7280">참고: Gemini Provider는 v0.2.6 버전 이후로 지원이 제거되었습니다.</font></sub>


#### 빌드 절차

```bash
git clone https://github.com/Jungjihyuk/horong-horong.git
cd horong-horong
make build
open ~/Library/Developer/Xcode/DerivedData/HorongHorong-*/Build/Products/Debug/호롱호롱.app
```

#### 뉴스 파이프라인 환경 (선택)

```bash
cd Agents/news_report
uv sync
```

#### 테스트

```bash
make app-test
```

---

## 🪔 사용법

각 기능의 자세한 동작·옵션은 별도 문서로 정리되어 있습니다.

| 문서 | 내용 |
|------|------|
| [`USER_GUIDE.md`](USER_GUIDE.md) | 메뉴바 탭별 기본 사용 가이드 |

### 데이터 저장 위치

- 타이머, 메모, 목표, 페르소나/비전, 앱 사용 기록, 통계 캐시, 카테고리 규칙: 로컬 SwiftData 저장소
- 뉴스 리포트, 로그, 메타데이터: 뉴스 설정의 리포트 저장 경로 아래 `data/reports`, `data/logs`, `data/meta`
- Agent 실험 계획과 결과물: Agent 설정의 실험 루트 폴더 아래 `outputs`
- Agent 아이디어 파일: Agent 설정의 실험 루트 폴더 아래 `ideas`

---

## 🤝 기여 방법

기여는 언제든 환영합니다. 🪔

1. **이슈로 먼저 의견을 남겨주세요** — 버그 / 기능 / 문서 무엇이든 좋습니다.
2. 논의가 정리되면 포크 → 브랜치(`feature/#이슈번호-짧은-설명`) → PR(base: `dev`) 순으로 작업해 주세요.
3. PR 본문은 [`CONTRIBUTING.md`](CONTRIBUTING.md)의 권장 형식을 따라 주세요.
4. 커밋, 이슈, PR 작성은 저장소의 `.claude` 스킬을 사용하면 프로젝트 컨벤션에 맞춰 생성할 수 있습니다.

> 자세한 기여 가이드 — *프로젝트가 추구하는 방향, 빠르게 머지되는 PR 체크리스트, 개발 환경 셋업, 커밋·PR 컨벤션* — 은 [`CONTRIBUTING.md`](CONTRIBUTING.md) ([English](CONTRIBUTING.en.md)) 를 참고해주세요.

### 행동 강령

프로젝트에 참여하기 전 행동 강령을 확인해 주세요.

- [한국어 행동 강령](CODE_OF_CONDUCT.md)
- [English Code of Conduct](CODE_OF_CONDUCT.en.md)

---

## 📄 라이센스

호롱호롱은 **소스 코드**와 **이미지·캐릭터 자산**을 분리해 라이센스를 적용합니다.

| 영역 | 라이센스 | 요약 |
|------|----------|------|
| 소스 코드 | [Apache License 2.0](LICENSE) | 자유로운 사용·수정·재배포 가능 (특허 그랜트 포함) |
| 이미지·캐릭터 (`Assets/`) | [© All Rights Reserved](Assets/LICENSE) | 호롱호롱 프로젝트 식별 용도로만 사용 가능 |
| "호롱호롱" 명칭·로고 | 정지혁의 비등록 상표 | [상표 정책](Assets/LICENSE) 참고 |

### 핵심 요약

- ✅ **소스 코드** — 자유롭게 사용·수정·상업적 이용 가능 (Apache 2.0). 단, 라이센스·저작권·NOTICE 보존 필수.
- ✅ **자산** — 호롱호롱을 *소개·리뷰·보도·인용*하는 용도, 본인 환경 스크린샷 공유는 자유.
- ❌ **자산** — 본인 캐릭터·마스코트로 사칭, 무관한 제품의 식별자로 재사용, 변형 후 본인 작품으로 표시, 상업적 굿즈 제작은 금지.
- 📩 그 외 사용은 [wlgur278@gmail.com](mailto:wlgur278@gmail.com) 으로 문의.

### 제3자 컴포넌트

본 프로젝트는 [HotKey](https://github.com/soffes/HotKey) (MIT License, © Sam Soffes) 를 의존성으로 포함합니다. 자세한 내용은 [`NOTICE`](NOTICE) 참고.

---

## ✨ 기여자

<div align="center">
<a href="https://github.com/Jungjihyuk">
<img src="https://avatars.githubusercontent.com/u/33630505?v=4" width="100px;" alt=""/><br />
<sub><b>정지혁</b></sub></a><br />
<a href="https://github.com/Jungjihyuk/horong-horong/commits?author=Jungjihyuk" title="Code">🛠️</a> 


🪔 *Made with a small flame.*

</div>
