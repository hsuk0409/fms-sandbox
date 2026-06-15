# Architecture & Interface Specification

본 문서는 FMS 시스템의 전체 시스템 아키텍처와 주요 컴포넌트 간의 통신 프로토콜 및 데이터베이스 스키마 설계 명세서입니다.

---

## 1. 시스템 아키텍처 & 데이터 흐름

전체 시스템은 다음과 같은 흐름으로 데이터를 교환합니다.

```mermaid
flowchart TB
    %% Nodes
    subgraph ROS2_Simulator [ROS2 Simulator Environment]
        Robot1["Robot Node 1 (Python)"]
        Robot2["Robot Node 2 (Python)"]
        GazeboSim["Gazebo Engine (Headless)"]
    end

    subgraph FMS_Server [FMS Backend Server]
        NestGateway["NestJS WebSocket Gateway"]
        NestController["REST API Controllers"]
        SyncWorker["Telemetry Sync Worker (Background)"]
    end

    subgraph Memory_Store [In-Memory Cache]
        RedisStore[("Redis Cache & Pub/Sub")]
    end

    subgraph DB_Store [Persistent Database]
        PostgresDB[("PostgreSQL Database")]
    end

    subgraph Client_App [Client Dashboard]
        Frontend["Web Dashboard (React/Three.js)"]
    end

    %% Connections
    GazeboSim <-->|ROS2 Topic| Robot1
    GazeboSim <-->|ROS2 Topic| Robot2

    Robot1 <-->|WebSocket Client| NestGateway
    Robot2 <-->|WebSocket Client| NestGateway

    NestGateway <-->|WebSocket Broadcast| Frontend
    NestController <-->|HTTP REST| Frontend

    NestGateway -->|Write Latest| RedisStore
    SyncWorker -->|Batch Write| PostgresDB
    RedisStore -->|Read Cache| SyncWorker
    NestController -->|Query Historical| PostgresDB
```

---

## 2. 실시간 WebSocket 인터페이스 명세

로봇 노드와 웹 대시보드는 NestJS WebSocket Gateway를 매개체로 소통합니다. 데이터 포맷은 JSON 형식을 사용합니다.

### 2.1. 로봇 -> FMS 백엔드

#### ① `robot:register` (최초 접속 및 등록)
로봇 노드가 기동 시 백엔드 서버에 최초로 연결을 확인하기 위해 보냅니다.
*   **Payload Schema:**
    ```json
    {
      "robotId": "amr_01",
      "model": "TurtleBot3_Burger",
      "maxSpeed": 0.22,
      "ipAddress": "192.168.1.10"
    }
    ```

#### ② `robot:telemetry` (주기적 상태 송신 - 10Hz 권장)
로봇이 실시간 주행 상태를 주기적으로 보고합니다.
*   **Payload Schema:**
    ```json
    {
      "robotId": "amr_01",
      "state": "MOVING", // IDLE, MOVING, EMERGENCY_STOP, ERROR, CHARGING
      "battery": 95.5,
      "pose": {
        "x": 1.24,
        "y": -0.85,
        "theta": 1.57 // Radian
      },
      "velocity": {
        "linear": 0.15,
        "angular": 0.05
      },
      "timestamp": 1718520000000
    }
    ```

---

### 2.2. FMS 백엔드 -> 웹 대시보드 (브로드캐스트)

#### ① `fms:robot_update` (실시간 로봇 위치 전송)
백엔드에 등록된 모든 로봇의 상태 및 위치 정보를 주기적으로 웹 화면에 전송합니다.
*   **Payload Schema:**
    ```json
    [
      {
        "robotId": "amr_01",
        "state": "MOVING",
        "battery": 95.5,
        "pose": { "x": 1.24, "y": -0.85, "theta": 1.57 },
        "connected": true,
        "updatedAt": "2026-06-16T08:40:00.000Z"
      }
    ]
    ```

---

### 2.3. 웹 대시보드 -> 백엔드 -> 로봇 (양방향 제어 명령)

#### ① `fms:command` (관제 명령 하달)
관제 화면에서 특정 로봇에 타겟 목적지를 설정하거나 강제 정지 등의 명령을 보냅니다.
*   **Payload Schema:**
    ```json
    {
      "robotId": "amr_01",
      "command": "MOVE_TO", // MOVE_TO, STOP, EMERGENCY_STOP, RESUME
      "targetPose": {
        "x": 5.5,
        "y": 2.3,
        "theta": 0.0
      }
    }
    ```

---

## 3. 데이터베이스 및 캐시 저장소 설계

### 3.1. PostgreSQL 테이블 스키마 초안

주요 엔티티 정보는 영구 적재 및 히스토리 조회를 위해 PostgreSQL에 저장됩니다.

#### ① `robots` (로봇 기본 정보 테이블)
```sql
CREATE TABLE robots (
    robot_id VARCHAR(50) PRIMARY KEY,
    model VARCHAR(100) NOT NULL,
    max_speed FLOAT NOT NULL,
    registered_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    is_active BOOLEAN DEFAULT TRUE
);
```

#### ② `robot_telemetry_history` (로봇 텔레메트리 히스토리)
*   **목적:** 동선 분석 및 히트맵 표현용 데이터 축적 테이블. (일정 보존 기한 설정 필요)
```sql
CREATE TABLE robot_telemetry_history (
    id BIGSERIAL PRIMARY KEY,
    robot_id VARCHAR(50) REFERENCES robots(robot_id) ON DELETE CASCADE,
    pose_x FLOAT NOT NULL,
    pose_y FLOAT NOT NULL,
    pose_theta FLOAT NOT NULL,
    linear_velocity FLOAT NOT NULL,
    battery_level FLOAT NOT NULL,
    robot_state VARCHAR(20) NOT NULL,
    recorded_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
CREATE INDEX idx_telemetry_robot_time ON robot_telemetry_history(robot_id, recorded_at DESC);
```

#### ③ `robot_alerts` (로봇 경고/오류 이력)
```sql
CREATE TABLE robot_alerts (
    id SERIAL PRIMARY KEY,
    robot_id VARCHAR(50) REFERENCES robots(robot_id) ON DELETE CASCADE,
    alert_level VARCHAR(10) NOT NULL, -- INFO, WARNING, CRITICAL
    message TEXT NOT NULL,
    resolved BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    resolved_at TIMESTAMP
);
```

---

### 3.2. Redis 캐시 키 설계
실시간 속도가 요구되는 텔레메트리 읽기 작업의 부하를 줄이기 위해 사용합니다.

*   **최신 상태 캐시 (Hash):**
    *   **Key:** `fms:robot:{robotId}:latest`
    *   **Fields:**
        *   `robotId` (string)
        *   `state` (string)
        *   `battery` (float)
        *   `x` (float)
        *   `y` (float)
        *   `theta` (float)
        *   `connected` (boolean)
        *   `updatedAt` (timestamp)
