# macOS M5 Development Setup Guide

본 문서는 M5 Apple Silicon Mac 환경에서 로봇 관제 시스템(FMS) 및 로봇 시뮬레이터를 100% 무료 도구로 효율적으로 셋팅하기 위한 설치 가이드입니다.

---

## 1. 개발 환경 구성 방식 선택 (Docker vs UTM VM)

ROS2와 Gazebo를 M5 맥북에서 구동할 때 가장 추천되는 개발 흐름은 다음과 같습니다.

| 구분 | 방법 A: UTM 가상 머신 (추천 - GUI 필요 시) | 방법 B: Docker Compose (백엔드 및 DB용) |
| :--- | :--- | :--- |
| **용도** | Ubuntu GUI 상에서 Gazebo 시뮬레이터 실행 | NestJS, PostgreSQL, Redis 등 인프라 구동 |
| **비용** | 100% 무료 | 100% 무료 (Docker Desktop Personal 기준) |
| **특징** | Apple Silicon 가속 하에 ROS2와 Gazebo가 가장 안정적으로 렌더링됨 | 설정이 간편하며 FMS 백엔드 서비스 테스트에 최적 |

---

## 2. [Step 1] 인프라스트럭처 구축 (Docker Compose)

프로젝트 루트 폴더 혹은 `server/` 디렉터리에 아래의 `docker-compose.yml`을 작성하여 FMS 구동에 필요한 데이터베이스와 캐시 서버를 한번에 띄웁니다.

### `docker-compose.yml` 예제
```yaml
version: '3.8'

services:
  # 1. PostgreSQL DB
  postgres:
    image: postgres:15-alpine
    container_name: fms-postgres
    restart: always
    ports:
      - "5432:5432"
    environment:
      POSTGRES_USER: fms_user
      POSTGRES_PASSWORD: fms_password
      POSTGRES_DB: fms_db
    volumes:
      - postgres_data:/var/lib/postgresql/data

  # 2. Redis Cache & Pub/Sub
  redis:
    image: redis:7-alpine
    container_name: fms-redis
    restart: always
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data

volumes:
  postgres_data:
  redis_data:
```

### 실행 명령어
```bash
# 백그라운드로 DB와 캐시 실행
docker compose up -d

# 실행 상태 확인
docker compose ps
```

---

## 3. [Step 2] UTM 가상머신에 ROS2 설치 (시뮬레이터 구동용)

### 3.1. UTM 설치 및 Ubuntu 이미지 준비
1. [UTM 공식 홈페이지](https://mac.getutm.app/)에서 UTM을 다운로드하여 설치합니다 (무료).
2. [Ubuntu 22.04 LTS Desktop (ARM64)](https://cdimage.ubuntu.com/jammy/daily-live/current/) ISO 이미지를 다운로드합니다.
3. UTM에서 새 가상 머신(Virtualize)을 만들고, OS로 Linux를 선택한 뒤 다운로드한 ISO를 불러옵니다.
4. **리소스 할당:** CPU Core: 4개 이상, RAM: 4GB~6GB 할당을 추천합니다.

### 3.2. Ubuntu VM 내 ROS2 Humble 설치
가상 머신 부팅 후 터미널에서 아래 명령을 통해 ROS2 Humble 데스크톱 버전을 설치합니다.

```bash
# 1. 로케일 설정
sudo apt update && sudo apt install locales
sudo locale-gen en_US en_US.UTF-8
sudo update-locale LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8
export LANG=en_US.UTF-8

# 2. ROS2 APT 저장소 추가
sudo apt install software-properties-common
sudo add-apt-repository universe
sudo apt update && sudo apt install curl -y
sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -o /usr/share/keyrings/ros-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu $(. /etc/os-release && echo $UBUNTU_CODENAME) main" | sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null

# 3. ROS2 Humble Desktop 및 개발 도구 설치
sudo apt update
sudo apt install ros-humble-desktop ros-dev-tools -y
```

### 3.3. TurtleBot3 패키지 및 시뮬레이터 설치
시뮬레이션 대상을 구동하기 위해 TurtleBot3 의존성을 설정합니다.

```bash
# TurtleBot3 패키지 설치
sudo apt install ros-humble-turtlebot3-gazebo ros-humble-turtlebot3-msgs ros-humble-navigation2 ros-humble-nav2-bringup -y

# .bashrc 파일에 환경 변수 등록
echo "source /opt/ros/humble/setup.bash" >> ~/.bashrc
echo "export TURTLEBOT3_MODEL=burger" >> ~/.bashrc
source ~/.bashrc
```

---

## 4. [Step 3] 가상머신과 호스트(Mac) 간 네트워크 설정

FMS 백엔드(macOS)와 가상 머신(Ubuntu/ROS2) 간 통신을 위해 IP 연결 상태를 확인해야 합니다.

1. **호스트 macOS IP 확인:**
   * 맥 터미널에서 `ifconfig` 혹은 `ipconfig getifaddr en0`를 쳐서 내부망 IP를 확인합니다 (예: `192.168.x.x`).
2. **UTM 가상머신 네트워크 모드 설정:**
   * UTM VM 설정(Settings) -> Network로 진입합니다.
   * Network Mode를 **Shared Network(공유 네트워크)** 또는 **Bridged (선택 가능 시)**로 설정합니다.
   * Ubuntu 터미널에서 `ping [맥북 IP]`가 성공하는지 확인합니다.
3. **ROS2 Python WebSocket Node 작성 시 주소 설정:**
   * 로봇 노드의 WebSocket 연결 경로를 `ws://[맥북 IP]:3000/` 형태로 설정하여 호스트의 NestJS로 데이터를 쏠 수 있게 구성합니다.
