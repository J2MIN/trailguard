# TrailGuard | Autonomous Trail Patrol Drone

A hexacopter that patrols off-limits hiking trails on its own, stops when it detects a person, and hands the decision to an operator on a web dashboard.

비법정 탐방로를 자율 순찰하는 드론 시스템입니다. 사람을 발견하면 드론이 멈추고, 관제 담당자가 영상을 확인한 뒤 경고 방송, 정찰 재개, 강제 복귀 중에서 선택합니다.

**팀장 · 개발 총괄.** 4인 졸업작품 팀을 이끌며 부품 선정과 구매, 기체 조립, FC 세팅부터 시스템 완성까지 개발을 주도했습니다. (순천향대학교 사물인터넷학과, 2026)

![비행 중인 TrailGuard 기체](images/flight.jpg)

## 시연

**1. 입력된 경로로 자동 정찰 시작**

![이륙과 자동 정찰](images/takeoff.gif)

**2. 드론 시점 영상에서 사람 탐지**

![YOLOv8n 사람 탐지](images/detection.gif)

**3. 사람을 발견하면 자동 정지**

![사람 발견 후 자동 정지](images/auto-stop.gif)

**4. 관제 화면에서 확인하고 조치**

![실시간 영상과 정찰 재개, 강제 복귀, 경고 방송 버튼](images/live-stream.jpg)

## 해결하려는 문제

비법정 탐방로에는 난간이나 이정표 같은 안전시설이 없어 사고가 나면 크게 다치기 쉽습니다. 기존 단속은 인력 순찰, 입구 CCTV, 현수막에 의존합니다. 그래서 위험한 지형은 살피기 어렵고, 대응이 늦으며, 기록도 수기로 남깁니다.

TrailGuard는 순찰과 발견, 기록을 드론과 관제 시스템이 맡고, 판단은 사람이 하도록 만들었습니다.

## 동작 흐름

```mermaid
flowchart TB
    A[순찰 경로 입력] --> B[자율 순찰]
    B --> C{사람 탐지}
    C -- 없음 --> B
    C -- 발견 --> D[자동 정지]
    D --> E[관제 화면 알림]
    E --> F{담당자 판단}
    F -- 경고 방송 --> E
    F -- 정찰 재개 --> B
    F -- 강제 복귀 --> G[복귀]
```

## 시스템 구조

```mermaid
flowchart TB
    subgraph Drone[드론]
        CAM[RealSense D455] --> PI[Raspberry Pi 5<br/>YOLOv8n]
        PI -- MAVLink 정지 신호 --> FC[Pixhawk Cube Orange+<br/>ArduPilot]
        GPS --> FC
        FC --> ESC[ESC / 모터]
        SPK[스피커]
    end
    subgraph Ground[관제]
        GW[Gateway] <--> API[FastAPI 서버]
        API <--> WEB[웹 대시보드]
        API <--> DB[(SQLite / 영상 파일)]
        MP[Mission Planner] <--> GW
    end
    FC <-- MAVLink / RF --> GW
    PI -- 실시간 영상 --> Ground
    Ground -- 경고 방송 --> SPK
```

## 구현 내용

### 기체
![직접 조립한 헥사콥터](images/airframe.jpg)

- 프레임, 모터, ESC, 배터리, 전원 장치를 부품 단위로 구해 헥사콥터를 조립했습니다.
- Pixhawk Cube Orange+를 설정하고 센서를 캘리브레이션했습니다.
- 비행 배터리의 전압을 DC-DC 컨버터로 낮춰 탑재 장비에 공급했습니다.

### 탐지와 정지
- RealSense D455 영상을 Raspberry Pi 5에서 YOLOv8n으로 분석합니다.
- 사람을 찾으면 MAVLink로 ArduPilot의 비행 모드를 바꿔 기체를 멈춥니다.

### 관제
- 드론 위치, 배터리, 실시간 영상, 침입 알림을 한 화면에 표시합니다.
- 상태와 알림은 WebSocket, 녹화 영상과 로그 조회는 REST API로 처리합니다.
- 담당자가 경고 방송을 시작하면 드론에 단 스피커에서 안내가 나옵니다.
- 탐지 시각과 위치, 녹화 영상, 담당자 메모를 저장합니다.

![녹화 영상 조회 화면](images/recordings.jpg)

## 기술 구성

| 구분 | 사용 기술 |
|---|---|
| 비행 | Pixhawk Cube Orange+, ArduPilot, MAVLink, Mission Planner |
| 탑재 컴퓨터 | Raspberry Pi 5, RealSense D455, YOLOv8n, Python |
| 관제 | FastAPI, WebSocket, SQLite, JavaScript |

## 현재 상태와 한계

- 졸업작품으로 제작하고 야외에서 시연한 프로토타입입니다. 실제 국립공원에서는 운용하지 않았습니다.
- 탐지 정확도, 정지까지 걸린 시간, 최대 비행시간은 측정 기록이 없어 수치로 제시하지 않습니다.
- 이 repo는 프로젝트 소개용이며 소스 코드는 포함하지 않습니다.

## 다음 단계

- 카메라 짐벌과 객체 추적
- 시뮬레이션 기반 데이터 수집과 학습
- 탐지 성능과 정지 거리 측정

이후 직접 제작한 드론 [Vertex](https://github.com/J2MIN/px4-ros2-autonomous-drone)에서는 PX4와 ROS 2로 차량 탐지, 짐벌 추적, 승인 기반 원형비행을 구현했습니다.
