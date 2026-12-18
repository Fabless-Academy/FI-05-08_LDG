# 👋 호기심과 끈기로 문제를 해결하는 엔지니어 이동근입니다.

## 🚀 About Me
- 🎯 **관심 분야** : RTL & FPGA Design, Physical Design (PI/PD), Embedded Systems (MCU)
- 🔧 **경험 분야** : Physical Design (Auto P&R / STA), RTL Design (Verilog HDL), Analog Circuit & Layout, Embedded Firmware


## 🎓 학력
- **한국외국어대학교 전자물리학과** (본전공)
- **한국외국어대학교 전자공학과** (복수전공)
- 학점 : 3.72/4.5
- 2027/2 졸업예정


## 🛠️ Skill
- **Languages :**
  <img src="https://img.shields.io/badge/C-3776AB?style=flat-square&logo=c&logoColor=white">
  <img src="https://img.shields.io/badge/Python-00599C?style=flat-square&logo=python&logoColor=white">
  <img src="https://img.shields.io/badge/Tcl-002855?style=flat-square&logo=gnubash&logoColor=white">
  <img src="https://img.shields.io/badge/Verilog-001F3F?style=flat-square&logoColor=white">
  
- **EDA & Circuit Tools :**
  <img src="https://img.shields.io/badge/Cadence%20Innovus-8B1E2B?style=flat-square&logoColor=white">
  <img src="https://img.shields.io/badge/Xcelium-8B1E2B?style=flat-square&logo=microchip&logoColor=white">
  <img src="https://img.shields.io/badge/Genus-8B1E2B?style=flat-square&logoColor=white">
  <img src="https://img.shields.io/badge/Tempus-8B1E2B?style=flat-square&logoColor=white">
  <img src="https://img.shields.io/badge/Virtuoso-8B1E2B?style=flat-square&logoColor=white">
  <img src="https://img.shields.io/badge/Synopsys%20ICC2-4B2E68?style=flat-square&logoColor=white">
  <img src="https://img.shields.io/badge/Multisim-265C4B?style=flat-square&logoColor=white">
  <img src="https://img.shields.io/badge/ModelSim-00599C?style=flat-square&logoColor=white">
  <img src="https://img.shields.io/badge/Xilinx%20Vivado-E01F27?style=flat-square&logo=amd&logoColor=white">

- **Embedded & Dev Environment :**
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black">
  <img src="https://img.shields.io/badge/Vi%20%2F%20Vim-019733?style=flat-square&logo=vim&logoColor=white">
  <img src="https://img.shields.io/badge/Arduino-00666C?style=flat-square&logo=arduino&logoColor=white">
  <img src="https://img.shields.io/badge/STM32-03234B?style=flat-square&logo=stmicroelectronics&logoColor=white">
  <img src="https://img.shields.io/badge/FreeRTOS-1B5E20?style=flat-square&logoColor=white">
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white">
  

## 🥇 수상
- [**학습공동체 HUFStudy 최우수상**]
  - **주제:** 아날로그 회로설계 및 Full Custom Layout 설계
  - **주관 / 기간:** 한국외국어대학교 교육혁신원 | 2024.12 ~ 2025.02
  - **활동 내용:**
    - **아날로그 회로 설계:** Folded Cascode, CMFB, Class A/B Amp 구조를 결합한 **3단 Fully-Differential Op-Amp** 설계 (Tr W/L 사이징을 통한 Input Bias 스펙 충족 및 저항비 조절로 목표 Gain 달성)
    - **시스템 검증 및 레이아웃:** 설계한 Op-Amp를 Switch 및 Comparator 회로와 연동해 목표 출력 파형을 검증하고, Comparator의 설계면적 **17.2% 축소하는 최적화** 수행


## 💻 경험 / 교육

### 한국팹리스산업협회(KFIA) 팹리스 점프업 일경험 프로그램
- **기간 :** 2026.11 ~ 진행 중
- **내용 :** 넥스트칩(Nextchip) 및 텔레칩스(Telechips) 상용 개발 보드 기반 시스템반도체 응용 및 임베디드 실무 프로젝트 수행
- 
-  **주요 프로젝트 — Telechips(TOPST) 운전자 주의 이탈 대응 시스템**
  - **아키텍처 :** AI-G(`TCC7500` NPU) · D3-G(Ubuntu, `IPC_Library`) · VCP-G(FreeRTOS `Zonal-VCP`) 3보드 Zonal 구조 연동
  - **핵심 구현 :** `yolov8n-pose_cut_quantized.enlight` INT8 모델 기반 Head Pose 추론(**~30 FPS, CPU 3%, MEM 38%**) 및 이탈 시간별 **5단계 안전 제어(`Level 0~4`: 감속·부저·비상등·비상정지, 래치·수동 복귀)** 설계
  - **문제 해결 :** D3-G SocketCAN 미지원 환경을 `/dev/tcc_ipc_micom` + `IPC_Library`로 우회 연동하고, JSON 파싱 오류 및 INT8 양자화 붕괴·NPU DMA 타임아웃 이슈를 검증해 1-stage 모델로 안정화

- **주요 프로젝트 — Nextchip(APACHE6) 4면 카메라 보정 및 위험 감지 기반 안전 제어 시스템**
  - **아키텍처 :** `APACHE6 보드` · `S5K3B6` 4채널 어안렌즈 센서 기반 Wayland 실시간 좌/우 분할 화면(360° AVM + 단일 채널 LDC 뷰) 구조 연동
  - **핵심 구현 :** 9×7(30mm) 체커보드 기반 캘리브레이션(`K`, `D`, `rvec`/`tvec`, 호모그래피, `.npz`/`.ini`) 및 어안렌즈 왜곡 보정(LDC)·3D 투영 구현, `T`/`0~3` 키 시점·채널 전환 UI와 **위험 객체 감지 빨간색 경고 영역 시각화·카메라 가림 판별 안전 제어 인터록** 통합
  - **문제 해결 :** 4면 영상 결합 시 **차량 사각형 꼭짓점(대각선 모서리) 영역의 왜곡·음영과 중앙 차량 이미지 정렬 오차**를 좌표·파라미터 재조정으로 보완하고, 타겟 보드 BusyBox 환경의 압축 해제·공유 라이브러리 경로 이슈를 해결해 최종 런타임 안정화

- **결과물 :** [Telechips](https://github.com/LDG-eng/Fabless-Academy-Telechips-Project/tree/main) | [Nextchip](https://github.com/Fabless-Academy/FI-05-T02-Project)

### ETRI 반도체 설계 교육 - Auto P&R 과정
- **기간 :** 2026.06 ~ 2026.08
- **사용 툴 :** Cadence Innovus / Tcl
- **내용 :** TSMC 130nm / GF 40nm / SAED 14nm 다중 공정 SoC P&R 및 계층적(Cluster/Top) 설계 수행
- **성과 :** Manual Latency 적용 및 Interactive ECO를 통한 **WNS/TNS 0.00ns** 달성, Power Plan 보강으로 **IR-Drop 약 40% 개선**, 14nm SNPU 프로젝트의 Top Design **면적 19.89% · 전력 2.74% 절감**

### ETRI 반도체 설계 교육 - Chip Synthesis & STA 분석
- **기간 :** 2026.01
- **사용 툴 :** Cadence Xcelium, Genus, Tempus / Tcl
- **내용 :** 45nm RISC-V(`mriscvcore`) 기반 RTL Sim → 논리 합성 → SDC 작성 → Pre-STA → Pre-Timing Sim 전 과정 수행 및 로그 기반 문법, 타이밍 디버깅

### ETRI Embedded SW 설계 교육
- **기간 :** 2025.08
- **사용 환경 :** STM32, C / FreeRTOS
- **내용 :** STM32 레지스터 직접 제어, UART 인터럽트 및 Timer 기반 25kHz PWM DC 모터 속도·방향 제어 구현, 로직 분석기 파형 정합성 검증

### ETRI Full Custom Layout 교육
- **기간 :** 2025.02
- **사용 툴 :** Cadence Virtuoso
- **내용 :** SR Latch, Comparator 등 단위 회로 기반 Full Custom Layout 설계, 레이아웃 면적 최적화 및 DRC/LVS 물리 검증 수행

### ETRI 아날로그 회로설계 교육
- **기간 :** 2025.02
- **사용 툴 :** Cadence Virtuoso
- **내용 :** Folded Cascode, CMFB, Class A/B 구조를 적용한 3단 Fully-Differential Op-Amp 설계, 트랜지스터 W/L 스케일링 및 DC/AC/Transient 시뮬레이션 기반 목표 스펙 검증

### 한국반도체아카데미(KSIA) - 반도체 제조공정 및 소부장 기술의 이해
- **기간 :** 2026.02 *(60시간)*
- **내용 :** 반도체 제조공정, 소자 특성 및 장비·요소기술 이론 및 실습


## 📂 프로젝트
### [UHF RFID 신호 기반 거리 추정 및 측위 프로젝트 (학부 졸업논문)](https://github.com/LDG-eng/uhf-rfid-distance-estimation)
- **기간 :** 2025.03 ~ 2025.11
- **Tool / Env :** Arduino, C, Python (R200 UHF RFID Reader, 5dBi Antenna)
- **내용 :** 0.1~2.0m 실내 환경의 RSSI 신호 노이즈 특성을 분석하고, Python 시뮬레이션 검증을 거쳐 Arduino C 기반 복합 필터링 알고리즘을 구현
- **성과 :** 기존 대비 **RMSE 8.2% 감소**, 0.1m 이내 거리 추정 정확도 **5.2%p 향상**, 1.6m 구간 정확도 **0% → 65% 이상** 개선

### [Verilog HDL 기반 다기능 디지털 시계 설계 프로젝트](https://github.com/LDG-eng/Verilog-Digital-Clock-with-Stopwatch-Alarm/blob/main/index.md)
- **기간 :** 2025.05 ~ 2025.06
- **Tool / Env :** Verilog HDL, ModelSim, Xilinx Vivado (ZCU104)
- **내용 :** Clock Generator, ms 단위 Stopwatch, 1분 Alarm 모듈을 분리한 계층형 RTL 아키텍처 설계 및 Vivado 합성 검증
- **성과 :** Testbench 파형 역추적으로 모드 전환 시 발생하던 Random State 및 Reset/Enable 타이밍 오류를 해결하고 동기식 초기화 로직으로 안정성 확보

### BJT 기반 다단 증폭기(AMP) 설계 프로젝트
- **기간 :** 2025.05 ~ 2025.06
- **Tool / Env :** Multisim
- **내용 :** 3단 BJT 증폭기 구조 설계 및 출력단 로딩 효과 방지를 위한 Emitter Follower 적용 및 바이어스 최적화
- **성과 :** 전압이득 **60.26dB**, 대역폭 **19.54kHz** 달성 (목표 스펙 대비 오차 2.3% 이내)


## 📜 어학 및 자격증
- OPIc IH (Intermediate High)
  - 취득일 : 2026.05.07
 
- 자동차운전면허 2종 보통
  - 취득일 : 2021.01.05


## 📫 Contact
- GitHub : <a href="https://github.com/LDG-eng"><img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white"/></a>
- E-mail : 4g0308@naver.com
