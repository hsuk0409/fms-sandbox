# Agent Instructions & Project Scaffold

이 파일은 `my-fms-sim` 리포지토리에서 작업을 수행하는 모든 AI 에이전트가 준수해야 할 개발 지침서입니다. 에이전트는 사용자의 질문에 답하거나 코드를 제안하기 전에 이 규칙을 반드시 먼저 읽고 엄격히 준수해야 합니다.

---

## 1. Project Overview & Tech Stack

이 프로젝트는 다수의 자율이동로봇(AMR) 시뮬레이션 환경을 구축하고, 이를 실시간으로 모니터링 및 관제(Traffic Control & Telemetry)하는 **로봇 관제 시스템(FMS)** 포트폴리오입니다.

*   **FMS Backend Server**: Node.js / TypeScript (NestJS 추천)
*   **Robot Simulator**: ROS2 Humble / Python / Gazebo (TurtleBot3 모델 활용)
*   **Database & Message Queue**: Redis (Pub/Sub & Cache), PostgreSQL (혹은 SQLite)
*   **Real-time Communication**: WebSockets (로봇 텔레메트리 스트리밍 및 제어)

---

## 2. Directory Structure

에이전트는 지정된 디렉터리 구조 외에 임의로 최상위 폴더나 중복 모듈을 생성해서는 안 됩니다.

```text
my-fms-sim/
├── docs/                    # 아키텍처 의사결정 문서(ADR) 및 기획서
│   └── adr/                 # 설계 결정 기록 (0001-*.md 형태로 보존)
├── simulator/               # ROS2 시뮬레이터 패키지 및 런칭 환경
│   ├── launch/              # Gazebo 시뮬레이터 실행 파일
│   └── src/                 # ROS2 토픽 송수신용 Python 노드
├── server/                  # NestJS 백엔드 관제 서버
│   ├── src/                 # 실시간 텔레메트리, REST API, WebSocket 게이트웨이
│   └── test/                # Jest 기반 테스트 코드
├── AGENTS.md                # 본 개발 지침서 (본 파일)
└── README.md                # 실행 가이드 및 프로젝트 요약