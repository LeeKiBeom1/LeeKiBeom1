<img src="./rover.svg" width="100%" alt="Lee Ki Beom · Firmware / Robotics / Edge AI">

센서로 주변을 읽고 모터를 제어하는 펌웨어를 개발합니다.  
지금은 **Jetson Orin Nano와 ROS 2**로 실내 자율주행 로봇을 만들고 있습니다.

## [TERRA](https://github.com/gayoung228/Project-Terra_self-driving) · 자율주행 로버

STM32F411RE 기반의 2륜 로버입니다. 양쪽 바퀴의 속도와 차체 방향을 측정해 주행 경로를 보정합니다.

<table><tr>
<td width="33%" valign="middle"><img src="https://github.com/user-attachments/assets/76a44b00-babc-426e-9e57-252335361766" width="240" alt="PID 직진 보정"></td>
<td width="33%" valign="middle"><img src="https://github.com/user-attachments/assets/70ce4938-a274-4442-9284-2226801bbdbe" width="240" alt="장애물 회피"></td>
<td width="33%" valign="middle"><img src="https://github.com/user-attachments/assets/3bbfaba0-c09e-4694-9a69-8f9ec7e2008b" width="240" alt="과속방지턱 통과"></td>
</tr><tr>
<td valign="top"><b>PID 직진 보정</b><br>엔코더와 자이로로 좌우 바퀴의 속도와 진행 방향을 보정합니다.</td>
<td valign="top"><b>장애물 회피</b><br>세 방향의 거리를 비교해 공간이 더 넓은 쪽으로 회전합니다.</td>
<td valign="top"><b>과속방지턱 통과</b><br>오르막과 내리막에 맞춰 속도를 조절하고 진행 방향을 바로잡습니다.</td>
</tr></table>

### 직접 맡은 작업

- **주행 제어** · 거리 센서 3개를 이용한 장애물 회피 알고리즘을 구현했습니다.
- **모터 보호** · 바퀴가 멈추면 한 번 재구동하고, 회전이 회복되지 않으면 정지하도록 구현했습니다.
- **하드웨어 및 일정 관리** · STM32 핀을 배정하고 하드웨어를 조립했으며 팀 일정을 관리했습니다.

## [AI 비전 기반 적응형 교통 신호 제어 시스템](https://github.com/LeeKiBeom1/iot_yolo_project)

CCTV에서 1초마다 집계한 차량 수를 기준으로 모형 신호등의 초록불 유지 시간을 조절합니다. 최근 5개 표본의 평균이 6대 이하면 5초, 6대 초과 11대 이하면 10초, 11대를 넘으면 15초 동안 초록불이 켜집니다.

<table><tr>
<td width="50%" align="center" valign="middle"><img src="https://github.com/user-attachments/assets/7fa07d90-060d-456d-8bef-ba24ae80fb68" width="340" alt="CCTV 차량 탐지"></td>
<td width="50%" align="center" valign="middle"><img src="https://github.com/user-attachments/assets/1f7e4ff5-5d24-46c0-8d41-83c7d80d7e0e" width="340" alt="STM32 모형 신호등 제어"></td>
</tr><tr>
<td valign="top"><b>AI 차량 탐지</b><br>Jetson이 영상 속 차량을 탐지해 Raspberry Pi로 차량 수를 전송합니다.</td>
<td valign="top"><b>실시간 신호 제어</b><br>Raspberry Pi가 결정한 신호 시간을 블루투스로 전달하면 STM32가 LED를 제어합니다.</td>
</tr></table>

### 직접 맡은 작업

- **신호 제어** · 평균 차량 수에 따라 신호 시간을 결정하고 STM32로 모형 신호등을 제어했습니다.
- **센서 데이터 수집** · Arduino로 온도·습도·밝기·소리를 측정해 중계 서버로 전송했습니다.
- **서버 및 데이터베이스 구축** · Raspberry Pi의 SQLite에 센서값을 저장하고, 서버 연결이 복구되면 Ubuntu의 MariaDB로 재전송하도록 구현했습니다.
- **데이터 시각화** · Metabase에서 차량 탐지 이력과 환경 측정값을 함께 조회할 수 있도록 대시보드를 구성했습니다.

**사용 기술** · C · STM32 · Arduino · Bluetooth · Raspberry Pi · SQLite · MariaDB · Metabase

## Projects

| 프로젝트 | 구현 내용 | 주요 기술 |
| --- | --- | --- |
| [실내 자율주행 로봇](https://github.com/LeeKiBeom1/jetson_car) | 지도에서 목적지를 선택해 이동하는 메카넘 휠 로봇을 개발 중입니다. | Jetson · ROS 2 · STM32 |
| [Yacht Dice](https://github.com/tuna1025/kccistc_YachtDice) | 웹캠으로 주사위 눈을 인식해 점수를 계산합니다. | YOLOv11 · Python |
| [체육관 예약](https://github.com/LeeKiBeom1/nongnong) | 웹에서 체육관 이용을 예약합니다. | Java · Spring Boot |
| [양갱 재고 관리](https://github.com/LeeKiBeom1/yanggaeng-app) | 매장에서 수기로 기록하던 재고를 앱으로 관리합니다. | TypeScript |

## Tech Stack

| 분야 | 사용 기술 |
| --- | --- |
| Firmware | `C` `C++` `STM32 HAL` `FreeRTOS` `STM32CubeMX` |
| Embedded Linux | `U-Boot` `Device Tree` `Linux Device Drivers` |
| Robotics & Vision | `ROS 2` `Qt` `Python` `OpenCV` `YOLOv11` |
| Backend | `Java` `Spring Boot` `MySQL` |
| Tools | `CMake` `Git` `GitHub` `VS Code` `IntelliJ IDEA` |

**Contact** · [soul3233@naver.com](mailto:soul3233@naver.com)
