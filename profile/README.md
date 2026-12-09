<div align="center">

<img src="assets/unity-gas-map.jpg" alt="Unity 발전소 디지털 트윈" width="100%"/>

# Doosan Quadruped Digital Twin

### 사족보행 로봇이 가상 발전소를 스스로 순찰하며<br/>계기판 · 열화상 · 가스 누출을 점검하는 디지털 트윈

<br/>

![ROS 2 Jazzy](https://img.shields.io/badge/ROS%202-Jazzy-22314E?style=for-the-badge&logo=ros&logoColor=white)
![Gazebo](https://img.shields.io/badge/Gazebo-Harmonic-F58113?style=for-the-badge)
![Unity](https://img.shields.io/badge/Unity%206-HDRP-000000?style=for-the-badge&logo=unity&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)

![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=flat-square&logo=python&logoColor=white)
![C#](https://img.shields.io/badge/C%23-Unity-239120?style=flat-square&logo=csharp&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white)
![MPC](https://img.shields.io/badge/MPC-OSQP-6E4C9F?style=flat-square)
![RL](https://img.shields.io/badge/RL-Genesis%20PPO-FF6F00?style=flat-square)
![Claude Code](https://img.shields.io/badge/AI%20Pair-Claude%20Code-D97757?style=flat-square&logo=claude&logoColor=white)

**코디세이(Codyssey) × 두산 디지털 트윈 팀 프로젝트** · 2026.09 ~ 2026.12 · 5인

<a href="https://github.com/codyssey-dt-doosan/32-dt-doosan-quadruped"><img src="https://img.shields.io/badge/📂_저장소_바로가기-32--dt--doosan--quadruped-181717?style=for-the-badge&logo=github"/></a>

[🧭 한눈에 보기](#-한눈에-보기) &nbsp;·&nbsp; [🎬 시연](#-시연) &nbsp;·&nbsp; [🤖 AI 활용](#-ai-활용) &nbsp;·&nbsp; [🧠 기술](#-기술-설계) &nbsp;·&nbsp; [✅ 검증](#-완성도와-검증) &nbsp;·&nbsp; [🚀 실행](#-실행-방법) &nbsp;·&nbsp; [👥 팀](#-팀원과-역할)

</div>

<br/>

## 🧭 한눈에 보기

> **"사람이 들어가기 위험한 발전소 점검을, 로봇에게 맡기기 전에 가상 공간에서 먼저 검증한다."**

발전소 설비 점검은 사람이 위험 구역을 직접 돌며 계기판을 읽고 가스 누출을 확인해야 하는 일입니다.
이 프로젝트는 그 순찰 업무를 **사족보행 로봇(Unitree Go2, 12 관절)** 에게 맡기는 전 과정을 **디지털 트윈**으로 구현했습니다.

<table>
<tr>
<th width="33%">🤖 AI 활용</th>
<th width="33%">🧠 기술 · 완성도</th>
<th width="33%">🎬 발표 · 시연</th>
</tr>
<tr>
<td valign="top">

**로봇 안의 AI**
- 🦿 PPO **강화학습** 보행 · 기립 정책
- 👁️ **컴퓨터 비전** 계기판 판독
- 🌡️ RGB · **열화상 정합**
- 💨 **누출원 탐색** 알고리즘

**개발 과정의 AI**
- 🤝 Claude Code 페어 프로그래밍<br/>(AI 공동 작성 커밋 **28개**)
- 📐 구현 전 **설계 spec** 문서화

</td>
<td valign="top">

**ROS 2 통합 시스템**
- 3개 모듈 + 관제를 **토픽 계약**으로 결합
- 목표 충돌은 **우선순위 mux**로 해결
- 1 kHz 토크 루프 **프로세스 분리**

**정량 검증**
- 테스트 코드 **69개 파일**
- 실측 기록 JSON **18개**
- 실패 · 한계까지 [REPORT](https://github.com/codyssey-dt-doosan/32-dt-doosan-quadruped/blob/main/REPORT.md)에 기록

</td>
<td valign="top">

**한 번에 재현**
- 🐳 **Docker 명령 3줄**로 재현
- 🎮 Unity **Play 한 번**에 자동 순찰

**보여줄 수 있는 결과**
- 🖥️ 실시간 3D 관제 대시보드
- 🎯 누출원 판정 오차 **0.48 m**
- 🏠 홈 도킹 오차 **0.147 m**

</td>
</tr>
<tr>
<td align="center"><a href="#-ai-활용"><b>AI 활용 자세히 →</b></a></td>
<td align="center"><a href="#-기술-설계"><b>기술 설계 자세히 →</b></a></td>
<td align="center"><a href="#-시연"><b>시연 자세히 →</b></a></td>
</tr>
</table>

### 📊 핵심 성과

<table>
<tr>
<td align="center" width="20%"><h2>20 / 20</h2><sub>💨 가스 누출원 탐색<br/>(오차 0.3 ~ 0.6 m)</sub></td>
<td align="center" width="20%"><h2>80 / 80</h2><sub>🔋 배터리 소진 전<br/>자율 복귀</sub></td>
<td align="center" width="20%"><h2>30 / 30</h2><sub>🦿 RL 관절 기립<br/>전도 회복</sub></td>
<td align="center" width="20%"><h2>&lt; 2 %</h2><sub>🔍 계기판 판독 오차<br/>(풀스케일 대비)</sub></td>
<td align="center" width="20%"><h2>9 / 9</h2><sub>🎮 Unity 통합<br/>시나리오 검사 PASS</sub></td>
</tr>
</table>

<br/>

## 🎬 시연

### 🔄 한 번의 순찰 시나리오

```mermaid
flowchart LR
    A([🏠 홈 출발]) --> B[🦿 웨이포인트 순찰]
    B --> C[🔍 계기판 판독<br/>열화상 점검]
    C --> D{💨 가스 감지?}
    D -- 아니오 --> B
    D -- 예 --> E[🎯 누출원 추적]
    E --> F[⚠️ 누출원 판정]
    F --> G[🔋 배터리 계산 후<br/>자율 복귀]
    G --> A
```

### 🖼 결과 화면

<p align="center">
  <img src="assets/unity-mirror.png" width="100%" alt="Unity HDRP 디지털 트윈 미러"/>
</p>
<p align="center"><b>🎮 Unity HDRP 디지털 트윈 미러</b><br/><sub>Gazebo에서 걷는 로봇을 Unity 발전소에 실시간 반영 · 로봇 카메라 화면과 점검 HUD 표시</sub></p>

<br/>

<p align="center">
  <img src="assets/dashboard.png" width="100%" alt="웹 3D 관제 대시보드"/>
</p>
<p align="center"><b>🖥️ 웹 3D 관제 대시보드</b><br/><sub>로봇 속도 · 순찰 상태 · 전도 감시, 실시간 3D 트윈, 전방 · 열화상 카메라 LIVE</sub></p>

<br/>

<table>
<tr>
<td width="50%" align="center"><img src="assets/unity-gas-map.jpg" height="250" alt="가스탱크 누출 구역"/></td>
<td width="50%" align="center"><img src="assets/unity-native-gauges.jpg" height="250" alt="3연장 계기판 판독"/></td>
</tr>
<tr>
<td align="center"><b>💨 가스탱크 누출 구역 탐지</b><br/><sub>경보 → 정지 → 지나온 경로로 복귀 → 홈 도킹 (오차 0.147 m)</sub></td>
<td align="center"><b>🔍 원본 설비 3연장 계기판 판독</b><br/><sub>3개 계기판 모두 신뢰도 0.94 ~ 0.98로 판독</sub></td>
</tr>
</table>

### 🎤 3분 시연 순서

| 시간 | 화면 | 보여주는 것 | 확인 포인트 |
|:---:|:---:|------|------|
| `0:00` | 🎮 Unity | **Play** 버튼 한 번 → 로봇 · 순찰 자동 초기화 | 수동 설정 없이 바로 출발 |
| `0:30` | 🎮 Unity | 웨이포인트 순찰 → 계기판 **정면 정렬 후 판독** | 3연장 계기판 신뢰도 0.94 ~ 0.98 |
| `1:15` | 🎮 Unity | 가스탱크 접근 → **경보 → 정지 → 역순 복귀** | 첫 경보 53.36 ppm, 복귀 9단계 |
| `2:00` | 🎮 Unity | 홈 도킹 | 홈 정지 오차 **0.147 m** |
| `2:20` | 🖥️ 웹 | 3D 트윈 · 카메라 LIVE · 이벤트 기록 | 위치 · 가스 · 점검 결과 실시간 표시 |

<sub>수치는 Unity 통합 검증 기록 [`docs/validation/unity-gas-map-integration.json`](https://github.com/codyssey-dt-doosan/32-dt-doosan-quadruped/blob/main/docs/validation/unity-gas-map-integration.json) · [`unity-native-gauges.json`](https://github.com/codyssey-dt-doosan/32-dt-doosan-quadruped/blob/main/docs/validation/unity-native-gauges.json) 기준입니다.</sub>

<br/>

## 🤖 AI 활용

AI는 **로봇의 두뇌**와 **팀의 개발 파트너**, 두 곳에서 썼습니다.

### 1️⃣ 로봇 안의 AI — 문제마다 맞는 기법을 골랐습니다

| 해결할 문제 | 적용한 AI · 최적화 기법 | 결과 |
|------|------|------|
| 🦿 험지에서 넘어지지 않고 걷기 | **Genesis PPO 강화학습** 보행 정책<br/><sub>마찰 · 질량 · 게인 · 지연 도메인 무작위화, Sim2Sim 설정 공유</sub> | 험지 10조건 PASS **15/30**<br/><sub>MPC 6/30 대비 2.5배</sub> |
| 🤸 넘어진 뒤 스스로 일어서기 | **PPO 기립 정책** + 시작 자세 커리큘럼<br/><sub>웅크림 → 엎드림 → 옆 → 뒤집힘</sub> | 기립 **30/30**, 평균 3.2 ~ 3.8 s<br/><sub>기존 자세 리셋 5.6 s</sub> |
| 🧭 장애물 사이 경로 찾기 | **샘플링 MPC**<br/><sub>729개 입력 시퀀스 롤아웃 · receding horizon</sub> | 복도 · 공장 순찰 **완주** |
| 🔍 아날로그 계기판 읽기 | **컴퓨터 비전**<br/><sub>HSV 패널 검출 → Otsu → 타원 정면화 → 극좌표 바늘 검출</sub> | 판독 오차 **< 2 % FS**<br/><sub>불확실하면 NaN으로 거부</sub> |
| 🌡️ 과열 지점 위치 찾기 | **RGB · 열화상 호모그래피 정합** + 3D raycast 추적<br/><sub>H = S · K<sub>rgb</sub> · K<sub>th</sub><sup>-1</sup></sub> | 바닥 반사 오탐 배제 |
| 💨 보이지 않는 가스 누출원 찾기 | **하이브리드 탐색**<br/><sub>바람 + 농도 구배 + Archimedean 나선 탈출 + tabu</sub> | **20/20** 성공<br/><sub>구배만 쓰면 2/20</sub> |

<table>
<tr>
<td width="50%" align="center"><img src="assets/factory_hybrid.png" alt="하이브리드 누출원 탐색"/></td>
<td width="50%" align="center"><img src="assets/factory_gradient.png" alt="구배만 사용한 탐색"/></td>
</tr>
<tr>
<td align="center"><b>✅ 하이브리드 탐색</b><br/><sub>가짜 농도 봉우리를 나선으로 탈출 → 누출원 도달</sub></td>
<td align="center"><b>❌ 구배만 사용 (비교 실험)</b><br/><sub>가짜 봉우리에 갇혀 누출원에 못 감</sub></td>
</tr>
</table>

### 2️⃣ 개발 과정의 AI — Claude Code와 함께 일한 방식

처음 다루는 ROS 2 · 로봇 제어 · 비전을 4개월 안에 통합하기 위해, AI를 **코드 생성기가 아닌 학습 · 설계 · 검증 파트너**로 썼습니다.

```mermaid
flowchart LR
  A["📚 학습<br/>개념 정리 노트"] --> B["📐 설계<br/>spec 문서"]
  B --> C["🧪 구현<br/>순수 함수 + 테스트"]
  C --> E["📏 검증<br/>시뮬레이션 실측"]
  E --> F["📊 기록<br/>REPORT · JSON"]
  E -. "🔎 실패하면 원인 분석" .-> B
```

| AI와 함께 한 일 | 저장소에 남은 근거 |
|------|------|
| 📚 **학습** — 처음 쓰는 ROS 2 · cv_bridge · OpenCV를 단계별로 정리 | [`gauge_ocr/STUDY.md`](https://github.com/codyssey-dt-doosan/32-dt-doosan-quadruped/blob/main/module2_inspection/gauge_ocr/STUDY.md) · [`thermal_fusion/STUDY.md`](https://github.com/codyssey-dt-doosan/32-dt-doosan-quadruped/blob/main/module2_inspection/thermal_fusion/STUDY.md) |
| 📐 **설계** — 구현 전에 목표 · 비목표 · 제약 · 검토한 대안을 문서로 확정 | [`docs/superpowers/specs/`](https://github.com/codyssey-dt-doosan/32-dt-doosan-quadruped/tree/main/docs/superpowers/specs/) · [`inspection_interface_design.md`](https://github.com/codyssey-dt-doosan/32-dt-doosan-quadruped/blob/main/module2_inspection/docs/inspection_interface_design.md) |
| 🧪 **구현** — ROS 없이 테스트할 수 있는 순수 함수부터 만들고 노드에 연결 | 테스트 코드 69개 파일<br/><sub>`gauge_ocr` 80 · `thermal_fusion` 42 · `inspection_common` 39 passed</sub> |
| 🔎 **디버깅** — 실측 로그에서 원인을 좁히고, 고친 뒤 같은 조건으로 다시 측정 | [REPORT §2.4 통합 트러블슈팅](https://github.com/codyssey-dt-doosan/32-dt-doosan-quadruped/blob/main/REPORT.md#24-시스템-통합-과정과-문제-해결) |
| 📏 **검증** — 시나리오별 PASS / FAIL 결과를 기계가 읽을 수 있는 기록으로 저장 | [`docs/validation/*.json`](https://github.com/codyssey-dt-doosan/32-dt-doosan-quadruped/tree/main/docs/validation/) 18개 |

> [!IMPORTANT]
> **AI를 쓰며 지킨 원칙**
> - **수치는 실행 결과에서만** — 보고서의 모든 수치는 실행 로그 · 단위 테스트 · 검증 JSON에서 옮겼습니다.
> - **못 잰 것은 못 쟀다고** — 측정하지 못한 항목과 한계를 [REPORT §6](https://github.com/codyssey-dt-doosan/32-dt-doosan-quadruped/blob/main/REPORT.md#6-한계와-남은-일)에 그대로 남겼습니다.
> - **기본 동작은 지킨다** — 새 기능은 옵트인 인자로 추가해, 기존 실행 경로가 바뀌지 않는지 회귀 측정했습니다.

<br/>

## 🧠 기술 설계

### 🧩 시스템 구성

```mermaid
flowchart TB
  subgraph VP["🏭 가상 플랜트"]
    direction LR
    GZ["Gazebo Harmonic<br/>물리 · 센서"] -. "WebSocket 브리지" .-> UM["Unity 6 HDRP 미러<br/>렌더 · 점검 HUD"]
  end
  subgraph AI["🤖 ROS 2 AI 모듈"]
    direction LR
    M2["🔍 모듈 2<br/>설비 점검"] --> MUX{{"목표 우선순위<br/>복귀 > 추적 > 순찰"}}
    M3["💨 모듈 3<br/>가스 안전"] --> MUX
    MUX --> M1["🦿 모듈 1<br/>험지 보행"]
  end
  subgraph MS["🖥️ 관제"]
    WEB["웹 3D 대시보드<br/>Three.js · 카메라 LIVE"]
  end
  VP -- "LiDAR · IMU · RGB · 열화상" --> AI
  AI -- "/cmd_vel · 관절 토크" --> VP
  AI -- "rosbridge · MJPEG" --> MS
```

### ✨ 모듈별 핵심 기능

<table>
<tr>
<td width="50%" valign="top">

#### 🦿 모듈 1 · 험지 보행
- **LiDAR 높이 지도**로 지형과 통과 가능 여부 계산
- **SRB 힘 · 토크 MPC + 1 kHz 관절 서보**로 12관절 보행
- 지도 기반 **발 디딤 위치 선택**으로 계단 · 배관 통과
- 경사에서 **Trot ↔ Crawl 자동 전환**
- 넘어지면 **관절 토크로 스스로 기립**
- 보너스: **강화학습(PPO) 보행 정책**과 MPC 비교

</td>
<td width="50%" valign="top">

#### 🔍 모듈 2 · 설비 점검
- 월드 지도로 설비별 **최적 점검 위치 계산**
- 웨이포인트 **자율 순찰** 경로
- OpenCV로 **아날로그 게이지 바늘 → bar 값** 판독
- 계기판 정면 정렬 후 판독 시작
- **RGB · 열화상 정합**으로 과열 지점 검출과 3D 위치 추정

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 💨 모듈 3 · 가스 안전
- **가우시안 플룸 모델**로 바람이 있는 가스 농도장 생성
- **바람 + 농도 구배 + 나선 탈출** 하이브리드 누출원 탐색
- 배터리 잔량과 귀환 거리로 **복귀 시점 계산**
- 지나온 경로의 **최단 경로로 자율 복귀**

</td>
<td width="50%" valign="top">

#### 🖥️ 디지털 트윈 미러 & 관제
- Gazebo 로봇을 **Unity 6 HDRP 발전소**에 실시간 반영
- Unity HUD로 **계기판 · 가스 · 열화상** 표시
- Unity Play만 누르면 시뮬레이터 **자동 초기화 후 순찰 시작**
- 브라우저 **Three.js 3D 대시보드**: 위치 · 궤적 · 목표 · 가스 · 경보 · 카메라

</td>
</tr>
</table>

### 🔧 핵심 설계 결정

| 부딪힌 문제 | 내린 결정 | 효과 |
|------|------|------|
| 여러 모듈이 동시에 이동 목표를 냄 | **목표 우선순위 계약** — 빈 `frame_id`는 "지금 비활성"으로 약속 | 모듈끼리 서로 몰라도 됨 (서비스 · 액션 없이 토픽만) |
| 50 Hz QP 계산이 1 kHz 토크 루프를 막음 | 토크 루프 `joint_servo`를 **별도 프로세스로 분리** | 서보 끊김 0, 최신 명령만 사용 |
| 640×480 영상이 상태 메시지 채널을 막음 | 영상은 **MJPEG**, 상태는 rosbridge **throttle + queue 1** | 늦은 메시지가 쌓이지 않는 관제 |
| 계기판을 잘못 읽으면 위험 판단이 틀어짐 | 신뢰도가 낮으면 **값 대신 NaN** — 오독보다 거부 | 지름 12 px 영상은 오독 대신 거부 |

<details>
<summary><b>🐛 통합 트러블슈팅 하이라이트 (펼치기)</b></summary>
<br/>

세 모듈을 `full_system.launch.py` 하나로 합치며 만난 문제들입니다. 전체 기록은 [REPORT §2.4](https://github.com/codyssey-dt-doosan/32-dt-doosan-quadruped/blob/main/REPORT.md#24-시스템-통합-과정과-문제-해결)에 커밋 해시와 함께 있습니다.

| 증상 | 원인 | 해결 |
|------|------|------|
| 가스 탐색이 기동 직후 순찰을 가로챔 | 가스를 감지하기 전에도 탐색 목표를 계속 발행 | 추적 단계 이후에만 목표 발행 + 회귀 테스트 추가 |
| 누출원 탐색 성공률이 20/20 → 2/20으로 떨어진 구성 | 런치 인자 `mode`가 전역으로 새어 다른 노드 설정을 덮음 | include에 `mode:=hybrid` 명시 + 누수 테스트 2개 |
| 옆에서 40 N으로 밀면 5/5 전도 | 착지점을 잠근 뒤 외란으로 몸이 밀려도 착지점이 고정 | 잠금 뒤 측방 재조정 → 전도 **0/3** |
| 기립 후 다시 걸으면 재전도 | 누운 동안 쌓인 LiDAR 셀이 발밑 지도를 오염 | 전도 중 지도 누적 정지 · 재개 시 캐시 초기화 → 재보행 **3/3** |

</details>

<br/>

## ✅ 완성도와 검증

| 항목 | 결과 |
|------|------|
| 🦿 순찰 완주 | 복도 · 공장 월드 다리 보행 순찰 각 **3/3 완주** |
| 🔗 세 모듈 통합 | 가스 감지 → 누출원 판정(실제 위치와 **0.48 m**) → 복귀 → 순찰 재개 |
| 🧠 RL 험지 보행 | 험지 10조건 PASS **15/30** (MPC 6/30 대비 2.5배) |
| ⚡ 전도 회복 시간 | 관절 기립 평균 **3.2 ~ 3.8 s** (기존 자세 리셋 5.6 s) |
| 🎮 Unity 통합 시나리오 | 계기판 → 공장기계 → 누출 경보 → 복귀 → 홈 도킹 검사 **9/9 PASS** |

<sub>전체 실험 조건과 수치는 [REPORT §3 결과](https://github.com/codyssey-dt-doosan/32-dt-doosan-quadruped/blob/main/REPORT.md#3-결과)에 정리했습니다.</sub>

<details>
<summary><b>🚧 알고 있는 한계와 다음 단계 (펼치기)</b></summary>
<br/>

- **세 모듈 동시 실측 반복**: 기본 스택에서 감지 → 탐색 → 판정 → 복귀 → 순찰 재개를 1회 확인했고, 다리 보행 위 반복 실측은 남았습니다.
- **Gazebo 계기판**: Gazebo 게이지 모델에 바늘이 없어, 판독 정확도는 단위 테스트와 Unity 경로에서 검증했습니다.
- **열화상 목표 연동**: 과열 지점 점검 목표는 계산하지만 아직 우선순위 mux에 연결하지 않았습니다.
- **순찰 순서 최적화**: 정차점이 월드마다 3곳이라 순서를 손으로 정했고, TSP 최적화는 넣지 않았습니다.

자세한 내용은 [REPORT §6](https://github.com/codyssey-dt-doosan/32-dt-doosan-quadruped/blob/main/REPORT.md#6-한계와-남은-일)에 있습니다.

</details>

<br/>

## 🚀 실행 방법

> [!TIP]
> 호스트에는 **Docker만** 있으면 됩니다. ROS 2와 Gazebo는 컨테이너 안에 모두 들어 있어 **macOS(Apple Silicon) · Windows(WSL2) · Linux** 에서 똑같이 실행됩니다.
> Docker에 **CPU 4코어 · 메모리 8 GB 이상**을 할당하는 것을 권장합니다. (이미지 약 6 GB)

### Step 1. 이미지 빌드

```bash
git clone https://github.com/codyssey-dt-doosan/32-dt-doosan-quadruped.git
cd 32-dt-doosan-quadruped
docker compose build        # 첫 빌드 약 4분 (MacBook Air M4 기준)
```

### Step 2. 통합 시뮬레이션 + 웹 관제 실행

```bash
docker compose run --rm --service-ports --name doosan-sim sim bash -lc "
  ros2 launch rosbridge_server rosbridge_websocket_launch.xml > /tmp/rosbridge.log 2>&1 &
  ros2 run web_video_server web_video_server --ros-args -p port:=8090 > /tmp/video.log 2>&1 &
  python3 -m http.server 8080 --bind 0.0.0.0 --directory /workspace/monitoring/web > /tmp/web.log 2>&1 &
  ros2 launch simulation full_system.launch.py gui:=false world:=factory"
```

### Step 3. 브라우저에서 확인

👉 **http://localhost:8080/?world=factory**

로봇이 순찰하며 계기판을 읽고, 가스 누출원을 찾아간 뒤 홈으로 돌아오는 과정을 볼 수 있습니다. 종료는 <kbd>Ctrl</kbd> + <kbd>C</kbd>.

<details>
<summary><b>🎮 (선택) Unity 디지털 트윈 미러로 보기</b></summary>
<br/>

```bash
docker compose up --build   # Gazebo(unity_plant 월드) + Unity 브리지 + 웹 관제
```

1. Unity 6 Editor에서 `Assets/Scenes/Plant_GazeboMirror.unity`를 엽니다.
2. **Play**를 누르면 Gazebo의 로봇이 Unity 발전소에 그대로 나타나 순찰을 시작합니다.
3. 웹 관제는 http://localhost:8080/?world=unity 에서 함께 볼 수 있습니다.

자세한 설정은 [unity/ROS2.md](https://github.com/codyssey-dt-doosan/32-dt-doosan-quadruped/blob/main/unity/ROS2.md)를 참고하세요.

</details>

<details>
<summary><b>⚙️ 월드 · 보행 방식 바꾸기</b></summary>
<br/>

마지막 줄의 `ros2 launch ...`만 바꿉니다.

| 목적 | 명령 |
|------|------|
| 복도 월드 | `ros2 launch simulation full_system.launch.py gui:=false world:=corridor` |
| 12관절 다리 보행 | `... world:=factory locomotion:=legged` |
| SRB 토크 MPC 보행 | `... world:=corridor locomotion:=walk real_time_factor:=0.5` |
| 순찰만 | `ros2 launch simulation patrol.launch.py gui:=false world:=factory` |

</details>

📚 모든 실행 옵션, 모듈별 단독 실행, 테스트 방법은 **[상세 실행 가이드 (RUNNING.md)](https://github.com/codyssey-dt-doosan/32-dt-doosan-quadruped/blob/main/RUNNING.md)** 에 있습니다.

<br/>

## 🛠 기술 스택

| 분류 | 기술 |
|:---:|------|
| **로봇 미들웨어** | ROS 2 Jazzy · ros_gz_bridge · CycloneDDS · rosbridge_suite · web_video_server |
| **시뮬레이션** | Gazebo Harmonic (물리 · LiDAR · IMU · 카메라 · 열화상) · Unity 6 (6000.6) HDRP |
| **보행 제어** | SRB MPC (OSQP) · 샘플링 MPC 내비게이션 · Elevation Map · Genesis PPO 강화학습 |
| **비전 · 인식** | OpenCV (게이지 판독, RGB · 열화상 정합) · NumPy · SciPy |
| **관제** | Three.js · roslib.js · HTML / CSS / JavaScript |
| **언어** | Python 3.12 · C# · SDF / URDF / XML |
| **인프라 · 테스트** | Docker · Docker Compose · colcon · pytest |
| **AI 개발 도구** | Claude Code (페어 프로그래밍 · 설계 spec · 테스트 · 디버깅) |

<br/>

## 👥 팀원과 역할

<table>
<tr>
<td align="center" width="20%">
<a href="https://github.com/hodoon"><img src="https://github.com/hodoon.png" width="90"/><br/><b>도훈</b></a><br/>
<sub>@hodoon</sub><br/><br/>
<code>모듈 1 보행</code><br/><code>시뮬레이션 · 통합</code>
</td>
<td align="center" width="20%">
<a href="https://github.com/kim3360"><img src="https://github.com/kim3360.png" width="90"/><br/><b>김태우</b></a><br/>
<sub>@kim3360</sub><br/><br/>
<code>모듈 2 순찰</code><br/><code>Unity 디지털 트윈</code>
</td>
<td align="center" width="20%">
<a href="https://github.com/dldnsgkr"><img src="https://github.com/dldnsgkr.png" width="90"/><br/><b>운학</b></a><br/>
<sub>@dldnsgkr</sub><br/><br/>
<code>모듈 2 점검 AI</code>
</td>
<td align="center" width="20%">
<a href="https://github.com/chmoon"><img src="https://github.com/chmoon.png" width="90"/><br/><b>채현</b></a><br/>
<sub>@chmoon</sub><br/><br/>
<code>모듈 3 가스 안전</code>
</td>
<td align="center" width="20%">
<a href="https://github.com/sooh329"><img src="https://github.com/sooh329.png" width="90"/><br/><b>수현</b></a><br/>
<sub>@sooh329</sub><br/><br/>
<code>웹 관제 시스템</code>
</td>
</tr>
</table>

<details>
<summary><b>📋 팀원별 주요 작업 (펼치기)</b></summary>
<br/>

| 팀원 | 주요 작업 |
|:---:|------|
| **도훈** | LiDAR 높이 지도, SRB 토크 MPC · 1 kHz 관절 서보, 발 디딤, Trot/Crawl 전환, 전도 회복, RL 보행 학습, Gazebo 월드와 Docker 통합, 실험 보고서 |
| **김태우** | 순찰 경로, Unity 6 HDRP 발전소 씬과 Gazebo 미러, Unity 점검 HUD(계기판 · 가스 · 열화상), Play 시 자동 초기화, 관제 대시보드 개선, 실행 가이드 |
| **운학** | 게이지 바늘 판독(`gauge_ocr`), RGB · 열화상 융합(`thermal_fusion`), 점검 위치 계산 공용 패키지(`inspection_common`) |
| **채현** | 가우시안 플룸 모델, 누출원 탐색(바람 · 구배 · 나선 탈출), 배터리 기반 자율 복귀, 오프라인 2D 시뮬레이터 |
| **수현** | Three.js 3D 관제 대시보드, 로봇 카메라 MJPEG 패널, Docker 빌드 수정 |

</details>

<br/>

## 📁 디렉터리 구조

```
32-dt-doosan-quadruped/
├── 🏭 simulation/           Gazebo 월드(corridor · factory · unity_plant), Go2 모델, 통합 런치
├── 🦿 module1_locomotion/   elevation_map · mpc_controller · fall_recovery · rl_training
├── 🔍 module2_inspection/   gauge_ocr · thermal_fusion · patrol_path · inspection_common
├── 💨 module3_gas_safety/   plume_sim · source_seeking · return_to_home
├── 🖥️ monitoring/web/       Three.js 3D 관제 대시보드
├── 🎮 unity/                Unity 6 연동 스크립트 · 씬 · 브리지
├── 📄 docs/                 설계 spec · 캡처 · 검증 기록(validation)
├── 🐳 Dockerfile · compose.yaml
├── 📘 RUNNING.md            상세 실행 가이드
└── 📊 REPORT.md             실험 보고서
```

## 📚 더 알아보기

| 문서 | 내용 |
|------|------|
| [RUNNING.md](https://github.com/codyssey-dt-doosan/32-dt-doosan-quadruped/blob/main/RUNNING.md) | Docker 환경, 모든 런치 인자, 모듈별 실행, 토픽 확인, 테스트 |
| [REPORT.md](https://github.com/codyssey-dt-doosan/32-dt-doosan-quadruped/blob/main/REPORT.md) | 알고리즘 흐름도, 정량 실험 결과, 트러블슈팅, 한계 |
| [unity/ROS2.md](https://github.com/codyssey-dt-doosan/32-dt-doosan-quadruped/blob/main/unity/ROS2.md) · [unity/INSPECTION.md](https://github.com/codyssey-dt-doosan/32-dt-doosan-quadruped/blob/main/unity/INSPECTION.md) | Unity 연동과 점검 씬 |
| [docs/architecture.md](https://github.com/codyssey-dt-doosan/32-dt-doosan-quadruped/blob/main/docs/architecture.md) | 설계 메모 |
| [docs/superpowers/specs/](https://github.com/codyssey-dt-doosan/32-dt-doosan-quadruped/tree/main/docs/superpowers/specs/) | 기능별 설계 spec (발 디딤 · 모듈 1 통합) |

<div align="center">
<br/>
<sub>Made with 🤖 by Team Doosan Quadruped · Codyssey 2026</sub>
</div>

<br/>

---

<details>
<summary><b>📋 원본 과제 소개: 32_DT_두산에너빌리티 보행 로봇 제어 (펼치기)</b></summary>
<br/>

### 32_DT_두산에너빌리티: 보행 로봇 제어
<img width="2048" height="640" alt="image" src="https://github.com/user-attachments/assets/20d2c149-6a01-4a69-952a-00d8d278bc69" />

### #1. 미션 소개

가상의 플랜트 환경(계단, 험지, 고온 구역)에서 4족 보행 로봇(Spot, Unitree 등)을 자율 주행시키고, 탑재된 센서로 아날로그 계기를 읽거나 가스 누출을 탐지하는 로봇 미들웨어 및 제어 엔지니어 양성을 목표로 합니다.

본 과정은 **Digital Twin 기반 로봇 관제 및 AI 기술 내재화를 목표로 하며,** 아래와 같이 Digital Twin을 구성합니다.

- 발전소 시설 3D 환경 모델
- 로봇 센서 데이터 시뮬레이션
- 설비 상태 점검 데이터
- 로봇 위치 및 작업 상태

이를 통해 실제 발전소 점검 작업을 가상 환경에서 테스트하고 로봇 알고리즘을 검증할 수 있습니다.

1. 교육 개요 및 목표

본 과정은 두산에너빌리티 로봇솔루션팀, DX추진팀, 발전소 정비팀 등 산업 현장에서 요구하는 '디지털 트윈 기반의 로봇 관제 및 AI 기술' 내재화를 목표로 합니다.

Digital Twin은 실제 물리 환경을 가상 공간에 동일하게 구현하고, 센서 데이터와 시뮬레이션을 통해 운영 상태를 분석하는 기술입니다.

단순한 시뮬레이션을 넘어, 고정밀 물리 엔진을 활용해 실제 발전소와 동일한 가상 환경(Virtual Plant)을 구축하고, 로봇을 매개로 현실과 가상을 연결하는 핵심 역량을 배양합니다.

- Locomotion Control: 험지에서의 보행 안정성 확보 및 전도 방지
- Inspection AI: 로봇의 눈(카메라)으로 아날로그 게이지를 읽고 디지털화(Digitization)
- Sim2Real: 시뮬레이션에서 학습한 보행 정책을 실제 로봇에 이식

2. Digital Twin 시스템 구성

본 미션의 Digital Twin 시스템은 다음과 같이 4가지 요소로 구성되며, ROS2 기반 데이터 스트림을 통해 다음과 같은 구조로 연결됩니다.

Virtual Plant → Robot Twin → Simulation Sensor Data → Inspection AI Processing → Monitoring System

- Robot Twin: 로봇 상태 및 센서 데이터 생성Inspection AI: 게이지 인식 / 가스 분석 / 열화상 분석Monitoring System: 분석 결과 및 로봇 상태 시각화Virtual Plant: 모든 데이터가 적용되는 가상 환경

[1. Virtual Plant] 발전소 환경을 가상 공간에 재현한 3D 시뮬레이션 환경

- 발전소 구조, 배관 및 설비, 계단 및 험지, 점검 구역 등

[2. Robot Twin] 실제 로봇을 가상 환경에 모델링한 디지털 로봇

- 센서 모델, 보행 제어 시스템 등

[3. Inspection Data] 로봇이 수집하는 설비 상태 데이터

- 계기판 수치, 열화상 데이터, 가스농도 등

[4. Monitoring System] Digital Twin 관제 시스템

- 로봇 위치 정보, 설비 상태, 점검 결과 등

본 미션의 발전소 환경 구축을 위하여 기본 3D Asset이 제공됩니다.

3. 개발 및 실습 환경

실제 로봇을 다루기 어려운 환경을 극복하기 위해 다음과 같은 소프트웨어 스택을 사용합니다.

- Languages: Python (ROS2 제어, AI), C++ (MPC 제어기 최적화)
- Frameworks:
    - Simulation: NVIDIA Isaac Sim (4족 보행 물리 최적화) 또는 Gazebo
    - Robot OS: ROS 2 (Nav2 네비게이션 스택)
    - AI: PyTorch (강화학습), OpenCV (계기판 인식)
- 3D Simulation Assets:
    - Map: 공장 내부 및 복도 미션 수행 공간.
    - Object: 로봇,팔레트 장애물, 가스 탱크 주요 시설물.
    - Animation: 로봇개 기본 이동 모션 및 넘어지는 모션
- Asset Package Download URL:
    - https://download.codysseycampus.kr/PBL_AssetPackge.zip

학습자는 제공된 Asset을 활용하여 시뮬레이션 환경을 구성하고, 필요 시 일부 오브젝트를 추가로 제작할 수 있습니다.

4. 세부 시나리오 및 수행 과제

본 과정은 실제 발전소 환경에서 발생할 수 있는 세 가지 모듈로 구성됩니다. 

[Module 1: Locomotion] 계단과 잔해물 "험지(Terrain) 돌파 제어"

- 시나리오: 지진으로 파이프가 널려 있는 바닥 환경에서 로봇 개가 넘어지지 않고 현장에 진입해야 합니다.
- 배경: 발전소 내부의 좁은 계단, 미끄러운 철판, 장애물 등을 극복하기 위해 지형 적응형 보행 모드(Trot, Crawl 등) 전환이 필요합니다.

[Module 2: Inspection AI] 사람 눈을 대신하는 "아날로그 게이지 & 열화상 점검"

- 시나리오: 사람이 접근하기 위험한 구역에서 로봇이 압력계를 읽고 과열된 배관을 찾아내야 합니다.
- 배경: 디지털 통신이 불가능한 아날로그 계기판을 로봇이 인식하고, 진동 및 조명 제약 조건을 극복해야 합니다.

[Module 3: Gas/Safety] 가스 누출원 추적 "후각(Olfactory) 네비게이션"

- 시나리오: 유독 가스 농도가 짙어지는 방향을 찾아 누출원을 탐지해야 합니다.
- 배경: 넓은 공장에서 가스 센서 알람 시, 로봇이 냄새를 맡듯 누출 위치를 추적해야 합니다.

---

### #2. 최종 결과물

본 미션의 최종 결과물은 아래 내용이 모두 포함된 GitHub Repository입니다.

- 레포지토리 구조:
    - module1_locomotion/: 험지 돌파 제어 관련 코드 및 설정 파일
    - module2_inspection/: 아날로그 게이지 및 열화상 점검 AI 코드
    - module3_gas_safety/: 가스 누출원 추적 및 자율 복귀 알고리즘 코드
    - simulation/: Isaac Sim 또는 Gazebo 시뮬레이션 환경 설정 및 에셋
    - docs/: 프로젝트 보고서 및 실행 가이드
- 필수 포함 내용:
1. [Module 1] Locomotion Control 구현 코드
    - 지형 인지 (Terrain Mapping) 알고리즘 및 Elevation Map 생성 코드
    - MPC (Model Predictive Control) 기반 보행 제어기 및 튜닝 코드
    - Fall Recovery (자동 복구) 시퀀스 구현 코드
2. [Module 2] Inspection AI 구현 코드
    - 아날로그 게이지 인식 (OCR/Computer Vision) 알고리즘 코드
    - 열화상 및 실화상 데이터 퓨전 시각화 코드
    - 최적 순찰 경로 (Viewpoint 기반) 생성 알고리즘 코드
3. [Module 3] Gas/Safety 구현 코드
    - 가스 누출 및 기류 시뮬레이션 환경 설정 파일
    - Source Seeking Algorithm (경사 하강법 기반) 구현 코드
    - 자율 복귀 (Return to Home) 로직 구현 코드
4. 통합 시뮬레이션 환경
    - 발전소 터빈룸 3D 맵 및 4족 보행 로봇 URDF 파일
    - 세 가지 모듈이 통합된 시뮬레이션 실행 스크립트
5. 프로젝트 보고서 (REPORT.md)
    - 각 모듈별 알고리즘 설명, 구현 과정, 문제 해결 내용 기술
    - 시뮬레이션 결과 및 평가 지표 분석 (보행 안정성, 점검 정확도, 자율성 등)
    - 디지털 트윈 관제 화면 연동 결과 캡처 및 설명
6. 실행 가이드 (README.md)
    - 환경 설정 방법 (필수 라이브러리, 시뮬레이터 설치 등)
    - 각 모듈별 실행 방법 및 예시 명령어
    - 시뮬레이션 결과 확인 방법
7. 모델링 구현(최소 조건)
    - 최소 크기: 복도(넓이 : 45m * 3.5m)(높이 : 4m), 공장(넓이 : 25m * 18m)(높이 : 7m)
    - 최소 수량: 험지 방해물 갯수(복도: 3개, 공장: 5개), 로봇개 (1개), 공장기계(1개)

---

### #3. 과제 목표

본 과제를 수행함으로써 학습자는 다음과 같은 목표를 달성할 수 있습니다.

- 로봇 미들웨어(ROS 2) 및 시뮬레이션(Isaac Sim/Gazebo) 활용 능력 습득: 복잡한 로봇 시스템을 제어하고 테스트하기 위한 필수 도구 활용 능력을 갖춥니다.
- 험지 보행 제어 알고리즘(MPC) 이해 및 구현: 다양한 지형에서 안정적인 4족 보행을 구현하기 위한 제어 이론 및 실습 경험을 쌓습니다.
- 로봇 비전 및 AI 기술 활용 능력 향상: 아날로그 계기판 인식, 열화상 데이터 처리 등 산업 현장에 필요한 실질적인 AI 기술을 습득합니다.
- 자율 주행 및 탐색 알고리즘 구현: 가스 누출원 추적, 자율 복귀 등 로봇의 자율적인 임무 수행을 위한 알고리즘을 구현합니다.
- 시스템 통합 및 디지털 트윈 연동 경험: 개별 모듈을 통합하고, 시뮬레이션 결과를 디지털 트윈 관제 시스템에 연동하는 전체적인 시스템 구축 경험을 얻습니다.

---

### #4. 목표 수행 시간

- 총 200시간

---

### #5. 기능 요구 사항

각 모듈별로 다음과 같은 세부 기능을 구현해야 합니다. 

[Module 1] Locomotion Control

1. 지형 인지 (Terrain Mapping): 로봇 센서(라이다/Depth 카메라)를 활용하여 바닥 높낮이 정보(Elevation Map)를 실시간으로 생성하고, 이를 기반으로 안정적인 발 디딤 위치를 결정하는 알고리즘을 구현합니다.
2. MPC 제어 (Model Predictive Control): 외란(무게 중심 변화 등)에도 안정적인 보행을 유지하도록 다음 5초간의 발 위치와 토크를 예측 제어하는 로직을 구현 및 튜닝합니다.
3. Fall Recovery: 시뮬레이션 환경에서 로봇이 넘어졌을 때 스스로 일어나는 자동 복구 시퀀스를 개발합니다.

[Module 2] Inspection AI

1. 게이지 독해 (OCR/Computer Vision): 로봇 이동 시 발생하는 카메라 흔들림 및 저조도 환경에서도 아날로그 압력계를 검출하고, 바늘 각도를 계산하여 수치 텍스트로 변환하는 알고리즘을 구현합니다. (오차 5% 이내 목표)
2. 열화상 퓨전: 열화상 카메라 데이터와 RGB 카메라 데이터를 정합하여, 특정 설비(예: 파이프 이음매)의 과열 여부를 정확히 시각화하는 기능을 구현합니다.
3. 순찰 경로 생성: 계기판 인식이 가장 용이한 위치(Viewpoint)를 경유하도록 최적화된 순찰 경로를 생성하는 알고리즘을 구현합니다.

[Module 3] Gas/Safety

1. 기류 시뮬레이션: 시뮬레이션 환경 내에 가스 누출원과 바람 효과를 적용하여 사실적인 가스 확산 환경을 구축합니다.
2. Source Seeking Algorithm: 가스 농도 구배를 따라 누출원으로 이동하는 경사 하강법 기반 탐색 로직을 구현합니다.
3. 자율 복귀 (Return to Home): 배터리 부족(20% 미만) 또는 통신 음영 구역 진입 예상 시 자동으로 충전 스테이션으로 복귀하는 로직을 구현합니다.

---

### #6. 결과 예시

- 시뮬레이션 실행 화면:
    - 로봇이 계단 및 험지를 안정적으로 통과하는 모습
    - 로봇 시점에서 아날로그 계기판을 인식하고 수치를 오버레이하는 화면
    - 열화상 정보가 퓨전된 설비 점검 화면
    - 가스 누출원을 찾아 이동하는 경로 시각화 화면
- 디지털 트윈 관제 화면:
    - 로봇의 위치 및 상태 정보 실시간 표시
    - 점검 결과(계기판 수치, 과열 여부) 및 가스 농도 맵 시각화
- 프로젝트 보고서:
    - 각 모듈별 알고리즘 흐름도 및 구현 코드 설명
    - 시뮬레이션 테스트 결과 (넘어짐 횟수, 인식 오차율 등) 그래프 및 표
    - 시스템 통합 과정 및 결과 분석

---

### #7. 제약 사항

- 시뮬레이션 기반 실습: 실제 로봇 하드웨어를 사용하지 않고, NVIDIA Isaac Sim 또는 Gazebo 기반의 고정밀 시뮬레이션 환경에서 모든 실습을 진행합니다.
- 운영체제: ROS 2 활용을 위해 Ubuntu Linux 환경 사용을 권장합니다.
- 프로그래밍 언어: Python (주 사용 언어) 및 C++ (일부 제어기 최적화 필요 시)을 사용합니다.

---

### #8. 보너스 과제 (선택)

필수 과제 외에 추가적인 도전을 원하는 경우 다음 과제를 수행할 수 있습니다.

- 실시간 데이터 대시보드 구축: 로봇이 수집한 데이터(위치, 센서 값, 점검 결과)를 웹 기반 대시보드에 실시간으로 시각화합니다.
- 다중 로봇 협업 제어: 두 대 이상의 로봇이 협력하여 넓은 구역을 효율적으로 순찰하거나 점검하는 시나리오를 구현합니다.
- 강화학습 기반 보행 제어: MPC 대신 강화학습 알고리즘(예: PPO, SAC)을 적용하여 험지 보행 성능을 향상시킵니다.
- 클라우드 기반 원격 관제: 로봇 제어 및 데이터 처리를 클라우드 환경으로 연동하여 원격에서 로봇을 관제하는 시스템을 구축합니다.

---

### #9. 동료 평가 질문 예시

동료의 GitHub 레포지토리에 접속하여 코드와 결과물을 확인한 뒤, 아래 질문에 대해 평가해 주세요.

- [Module 1] Locomotion Control:
    - [ ]  계단 같은 험지 데이터를 센서로 수집했을 때, 어떻게 노이즈를 걸러내어 Elevation Map을 생성하며, 이를 기반으로 발 디딤 위치를 결정하는 알고리즘은 어떻게 설계되었습니까?
    - [ ]  외란(충격 등)이 발생하여 균형이 무너질 때, MPC 제어기는 어떻게 상태 변화를 감지하고, 자세 회복을 위해 필요한 다음5초간의 발 토크 값을 계산합니까?
    - [ ]  로봇이 넘어졌을 때 시스템은 어떻게 현재 상태를 '넘어짐'으로 판단하며, 어떤 순서의 관절 제어 시퀀스를 통해 스스로 기립합니까?
- [Module 2] Inspection AI:
    - [ ]  이동 중 카메라 흔들림이나 조명 변화가 발생했을 때, 어떻게 이미지를 전처리하여 바늘과 숫자를 명확히 구분하고 수치를 추출합니까?
    - [ ]  열화상 카메라와 실화상 카메라는 위치가 서로 다릅니다. 두 이미지를 겹칠 때 발생하는 위치 오차를 어떻게 수학적으로 보정하여 정확하게 매핑하였습니까?
    - [ ]  순찰 경로를 생성할 때, 단순히 대상에 접근하는 것을 넘어 '인식이 가장 잘 되는 각도와 거리'를 산출하기 위해 어떻게 가중치나 비용을 계산하였습니까?
- [Module 3] Gas/Safety:
    - [ ]  가스 농도가 불규칙하게 변하는 확산 환경에서, 탐색 알고리즘은 어떻게 농도 구배를 분석하여 누출원의 방향 벡터를 결정하고 이동합니까?
    - [ ]  배터리 부족 등의 비상 상황이 발생하면 언제 복귀 모드가 트리거되며, 이때 장애물을 피하며 최단 거리로 돌아오기 위한 경로 계획은 어떻게 수립됩니까?
- Digital Twin 시스템:
    - [ ]  Virtual Plant, Robot Twin, Inspection Data, Monitoring System으로 구성된 Digital Twin 구조에서 각 구성 요소는 어떤 역할을 수행하며, 실제 발전소 환경을 어떻게 가상 환경에 반영하였습니까?
    - [ ]  로봇이 시뮬레이션 환경에서 수집한 센서 데이터(위치, 가스 농도, 계기판 정보 등)는 Digital Twin 관제 시스템으로 어떻게 전달되고 시각화됩니까? 이 과정에서 데이터 동기화 문제는 어떻게 해결하였습니까?
    - [ ]  Sim2Real 관점에서, 시뮬레이션 환경에서 학습한 보행 정책이나 점검 알고리즘이 실제 로봇 환경에서도 동작하도록 하기 위해 어떤 차이를 고려하였습니까?
- 통합:
    - [ ]  보행, 점검, 가스 탐지라는 서로 다른 기능의 모듈들이 하나의 시뮬레이션 환경에서 동시에 실행됩니다. 이때 각 모듈(ROS2 Node) 간의 데이터 병목 현상이나 메모리 충돌을 방지하기 위해 어떻게 통신 구조(Topic/Service/Action)를 설계하고 자원을 배분하였습니까?
    - [ ]  시뮬레이터에서 생성되는 로봇의 위치 좌표와 센서 데이터를 관제 화면으로 전송할 때, 통신 지연을 최소화하고 실시간성을 확보하기 위해 어떻게 데이터 전송 프로토콜을 구성하고 동기화를 맞추었습니까?
    
- **심층 인터뷰**

다음 질문을 통해 동료의 이해도와 설계 사고를 확인한다.

- [Module 1] Locomotion Control:
    - MPC 제어기의 예측 구간(Prediction Horizon) 설정이 보행 안정성에 미치는 영향은 무엇입니까? 최적의 값을 선정한 근거는 무엇입니까?
    - 지형 인지 시 발생할 수 있는 센서 노이즈를 어떻게 처리했습니까?
    - 다양한 보행 모드(Trot, Crawl 등) 간 전환 기준 및 방식은 어떻게 설계했습니까?
- [Module 2] Inspection AI:
    - 아날로그 계기판 인식을 위해 어떤 컴퓨터 비전 기술(예: Edge Detection, Hough Transform, Deep Learning)을 사용했습니까? 해당 기술을 선택한 이유는 무엇입니까?
    - 열화상 데이터와 RGB 데이터의 정합(Registration) 과정에서 발생할 수 있는 오차를 어떻게 최소화했습니까?
    - 순찰 경로 최적화를 위해 어떤 알고리즘(예: TSP, A*)을 사용했습니까? Viewpoint 제약 조건을 어떻게 반영했습니까?
- [Module 3] Gas/Safety:
    - 가스 확산 시뮬레이션을 위해 어떤 모델을 사용했습니까? 실제 환경과의 차이점을 어떻게 고려했습니까?
    - Source Seeking Algorithm이 국소 최적해(Local Optima)에 빠지지 않도록 어떤 전략을 사용했습니까?
    - 자율 복귀 시 동적 장애물 회피는 어떻게 구현했습니까?
- Digital Twin 시스템:
    - 본 프로젝트에서 구축한 Digital Twin 환경은 실제 발전소 환경의 어떤 요소들을 가상 환경에 반영하고 있습니까? 실제 환경과의 차이를 어떻게 최소화하려고 하였습니까?
    - Virtual Plant와 Robot Twin 사이의 데이터 흐름은 어떻게 설계되었습니까? 센서 데이터 생성 및 처리 과정에 대해 설명해 주십시오.
    - 시뮬레이션 환경에서 생성된 점검 데이터(계기판 수치, 가스 농도 등)를 관제 시스템에서 활용하기 위해 어떤 데이터 구조 또는 통신 방식(예: ROS2 Topic, 메시지 타입)을 사용하였습니까?
    - Digital Twin 환경이 단순한 시뮬레이션을 넘어 실제 발전소 점검 업무에 활용되기 위해서는 어떤 추가적인 기술 요소가 필요하다고 생각합니까?
- 전체:
    - 본 프로젝트를 수행하면서 가장 어려웠던 기술적 문제는 무엇이었으며, 이를 어떻게 해결했습니까?
    - 실제 산업 현장에 본 시스템을 적용할 때 고려해야 할 추가적인 사항은 무엇이라고 생각합니까?


</details>
