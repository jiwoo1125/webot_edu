# webot_edu

2025년 7월 29일 ~ 8월 1일, WeGo Robotics의 ROS·ERP42(자율주행 교육용 차량) 교육을 들으면서 만든 실습 워크스페이스입니다. 수업 4일 동안 예제를 따라 치면서 쌓인 catkin 워크스페이스를 그대로 올려둔 것이라, 다시 볼 때 필요한 스크립트만 남기고 빌드 산출물은 정리했습니다.

- 환경: Ubuntu 20.04, ROS1 Noetic, Python 3
- 차량/시뮬레이터: ERP42, MORAI SIM (`morai_msgs`)
- 패키지: `src/test` 하나 (Python 스크립트 14개)

## 디렉터리 구조

```
webot_edu/
├── src/
│   ├── CMakeLists.txt              # catkin_init_workspace가 만드는 링크 (표준)
│   ├── test/                       # 실습 패키지
│   │   ├── scripts/                # 01~14 실습 스크립트 + note.txt
│   │   ├── config/config.cfg       # 빈 템플릿
│   │   ├── include/header.h        # 빈 템플릿
│   │   ├── launch/launch.launch    # 빈 템플릿
│   │   ├── msg/msg.msg             # 빈 템플릿
│   │   ├── src/src.cpp             # 빈 템플릿
│   │   ├── CMakeLists.txt
│   │   └── package.xml
│   ├── velodyne/                   # 서브모듈 (ros-drivers/velodyne)
│   └── MORAI-ROS_morai_msgs/       # 서브모듈 (MORAI-Autonomous/MORAI-ROS_morai_msgs)
└── .gitignore
```

`build/`, `devel/`은 수업 당시 커밋에 같이 들어가 있었지만 지금은 `.gitignore`로 제외했습니다. `src/test`의 `config.cfg`, `header.h`, `launch.launch`, `msg.msg`, `src.cpp`는 수업 중 채우지 않은 빈 템플릿이라 내용이 없습니다.

## 실습 스크립트

| 파일 | 주제 | 하는 일 |
| --- | --- | --- |
| `01_pub.py` | 토픽 발행 | `/counter`에 `std_msgs/Int32`를 1씩 증가시켜 10Hz로 발행 |
| `02_sub.py` | 토픽 구독 | `/counter`를 구독해 받은 값을 출력 |
| `03_pub_class.py` | 클래스화 | 01번을 노드 클래스로 다시 작성 |
| `04_sub_class.py` | 클래스화 | 02번을 콜백 메서드가 있는 클래스로 다시 작성 |
| `05_pub_class_turtlesim.py` | turtlesim 제어 | `/turtle1/cmd_vel`에 `Twist`(linear.x=1.0, angular.z=1.0)를 계속 발행해 원을 그림 |
| `06_sub_class_turtlesim.py` | turtlesim 상태 | `/turtle1/pose`를 구독해 x 좌표 출력 |
| `07_pub&sub_class_turtlesim.py` | 발행+구독 | pose를 받아 1<x,y<10 안에 있으면 속도·각속도를 랜덤으로, 벽 쪽이면 되돌아오는 값으로 cmd_vel 발행 |
| `08_sub_class_lidar.py` | 라이다 데이터 | `/lidar2D`(`LaserScan`)를 구독해 `angle_min`/`angle_increment`로 인덱스별 각도를 계산해 출력 |
| `09_sub_class_lidar_estop.py` | 라이다 E-stop | 전방 ±45°, 3m 이내에 물체가 있으면 `brake=1.0`/`accel=0`, 없으면 `accel=1.0`을 `/ctrl_cmd_0`에 발행 |
| `10_sub_class_lidar_avoid.py` | 장애물 회피 | ±90° 범위 장애물의 위치를 좌/우 여유 공간과 비교해 `steering`을 ±1.0으로 꺾고 `accel=0.5` 유지 |
| `11_sub_class_lidar_avoid_p.py` | P 제어 회피 | ±45° 장애물 기준으로 좌/우 여유 공간의 중간 각도를 조향 목표로 잡고 P 게인 0.5를 곱해 발행 (계속 전진) |
| `12_sub_class_lidar_avoid_multi.py` | 다중 구간 회피 | ±90° 끝단 인덱스를 찾아 좌/우/장애물 사이(mid) 세 구간 중 가장 넓은 곳의 중간 각도로 조향, `accel=0.1`로 서행 |
| `13_sub_class_camera.py` | 카메라 영상 | `/image_jpeg/compressed`(`CompressedImage`)를 `cv_bridge`로 변환해 창에 표시, `q`로 종료 |
| `14_sub_class_lane_detection.py` | 차선 검출 | 노란 차선을 HSV로 마스킹 → ROI 원근 변환 → 이진화 → 히스토그램으로 좌/우 차선 중심 산출 → 화면 중앙과의 차이에 P 게인 0.5를 곱해 `steering` 발행, `accel=0.2` |

## 사용한 토픽

| 토픽 | 타입 | 방향 | 사용하는 스크립트 |
| --- | --- | --- | --- |
| `/counter` | `std_msgs/Int32` | 발행 | 01, 03 |
| `/counter` | `std_msgs/Int32` | 구독 | 02, 04 |
| `/turtle1/cmd_vel` | `geometry_msgs/Twist` | 발행 | 05, 07 |
| `/turtle1/pose` | `turtlesim/Pose` | 구독 | 06, 07 |
| `/lidar2D` | `sensor_msgs/LaserScan` | 구독 | 08, 09, 10, 11, 12 |
| `/ctrl_cmd_0` | `morai_msgs/CtrlCmd` | 발행 | 09, 10, 11, 12, 14 |
| `/image_jpeg/compressed` | `sensor_msgs/CompressedImage` | 구독 | 13, 14 |

## 빌드와 실행

```bash
# 서브모듈까지 함께 받을 때
git clone --recurse-submodules https://github.com/jiwoo1125/webot_edu.git
# 이미 클론했다면
git submodule update --init --recursive

cd webot_edu
catkin_make
source devel/setup.bash

rosrun test 01_pub.py
rosrun test 02_sub.py
```

`morai_msgs`, `cv_bridge`, `opencv`, `turtlesim` 패키지가 필요합니다. 빌드 중 의존성 오류가 나면:

```bash
rosdep install --from-paths src -i -y
```

## 메모

`src/test/scripts/note.txt`에 수업 중 참고한 링크를 모아뒀습니다 (ROS 폴더 구조, velodyne 튜토리얼, F1TENTH 젯슨 연결, OpenCV `cvt_color` 예제, `rosdep install` 해결법 등).
