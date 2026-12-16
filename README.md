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

## Projects

| 프로젝트 | 구현 내용 | 주요 기술 |
| --- | --- | --- |
| [실내 자율주행 로봇](https://github.com/LeeKiBeom1/jetson_car) | 지도에서 목적지를 선택해 이동하는 메카넘 휠 로봇을 개발 중입니다. | Jetson · ROS 2 · STM32 |
| [교통 관제 시스템](https://github.com/LeeKiBeom1/iot_yolo_project) | 영상 인식 결과와 센서 측정값으로 교통 신호를 제어합니다. | Computer Vision · C |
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
