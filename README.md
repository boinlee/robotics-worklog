# Robotics Worklog

단일 팔로 트레이를 운반하는 **LEKIWI**와 양팔로 테이블을 정리하는 **XLEROBOT**의 개발 기록입니다. 아래 장면을 누르면 각 프로젝트의 Isaac Sim 전체 영상이 열립니다.

[코드·영상 모아보기](LINKS.md) · [날짜별 기록](TIMELINE.md) · [검증 범위](docs/evidence.md) · [관련 비전 프로젝트](docs/related-work.md)

| [LEKIWI · 단일 팔 물류](https://github.com/boinlee/LEKIWI) | [XLEROBOT · 양팔 테이블 정리](https://github.com/boinlee/XLEROBOT) |
| --- | --- |
| [![트레이 아래 홈을 잡는 단일 팔](https://raw.githubusercontent.com/boinlee/LEKIWI/main/media/frame-456.png)](https://drive.google.com/file/d/1kcQWf-_HEkCNpVWINOlIS3XsZzBLTjvk/view) | [![얼룩을 닦는 양팔 로봇](https://raw.githubusercontent.com/boinlee/XLEROBOT/main/media/frame-803.png)](https://drive.google.com/file/d/1WkwRq0QLvZG1RTKJBfCMkkJisjQOA_9_/view) |
| [▶ 물류 영상 · 52.5초](https://drive.google.com/file/d/1kcQWf-_HEkCNpVWINOlIS3XsZzBLTjvk/view) · [6개 장면](LEKIWI/README.md#영상-구간표) | [▶ 카페 영상 · 89초](https://drive.google.com/file/d/1WkwRq0QLvZG1RTKJBfCMkkJisjQOA_9_/view) · [9개 장면](XLEROBOT/README.md#영상-구간표) |
| 상자 두 개를 담고 트레이를 들어 랙으로 운반합니다. | 행주를 집어 얼룩을 닦고 컵·접시·쓰레기를 정리합니다. |
| [실물 제어](https://github.com/boinlee/LEKIWI/tree/main/control) · [학습](https://github.com/boinlee/LEKIWI/tree/main/training) · [시뮬레이션](https://github.com/boinlee/LEKIWI/tree/main/simulation) · [검증 자료](https://github.com/boinlee/LEKIWI/tree/main/results) | [실물 제어](https://github.com/boinlee/XLEROBOT/tree/main/control) · [학습](https://github.com/boinlee/XLEROBOT/tree/main/training) · [시뮬레이션](https://github.com/boinlee/XLEROBOT/tree/main/simulation) · [검증 자료](https://github.com/boinlee/XLEROBOT/tree/main/results) |
| [LEKIWI 작업별 코드와 기록](LEKIWI/README.md) | [XLEROBOT 작업별 코드와 기록](XLEROBOT/README.md) |

## 작업별 바로가기

| 작업 | LEKIWI | XLEROBOT |
| --- | --- | --- |
| 하드웨어 연결 | [팔 상태 수신과 명령 제한](https://github.com/boinlee/LEKIWI/blob/main/control/arm.py) | [3보드 구성 검사](https://github.com/boinlee/XLEROBOT/blob/main/control/configuration.py) · [토크 해제](https://github.com/boinlee/XLEROBOT/blob/main/control/torque_shutdown.py) |
| 조작과 기록 | [티칭 자세 재생](https://github.com/boinlee/LEKIWI/blob/main/control/replay.py) · [ArUco 비교](https://github.com/boinlee/LEKIWI/blob/main/control/station_reference.py) | [양팔 원격조작](https://github.com/boinlee/XLEROBOT/blob/main/control/teleop_leaders.py) · [시연 녹화](https://github.com/boinlee/XLEROBOT/blob/main/control/recording_app.py) |
| 학습 데이터 | [박스 검출](https://github.com/boinlee/LEKIWI/blob/main/training/bbox/build_dataset.py) · [대상 추적](https://github.com/boinlee/LEKIWI/blob/main/training/bbox/build_target_dataset.py) | [테이블 라벨 생성](https://github.com/boinlee/XLEROBOT/blob/main/training/label_table_clearing.py) · [관측 방식 비교](https://github.com/boinlee/XLEROBOT/blob/main/training/table_act_variants.py) |
| 정책 학습 | [RGB ACT](https://github.com/boinlee/LEKIWI/blob/main/training/train_rgb_act.py) · [ACT·SmolVLA](https://github.com/boinlee/LEKIWI/blob/main/training/native_act/run_pipeline.sh) · [YOLO-ACT](https://github.com/boinlee/LEKIWI/tree/main/training/yolo_act) | [작업별 ACT](https://github.com/boinlee/XLEROBOT/blob/main/training/train_labeled_act.py) · [분리수거 모델 3종](https://github.com/boinlee/XLEROBOT/blob/main/training/train_table_act_variants.sh) |
| 추론과 실행 | [RGB·박스 좌표 추론](https://github.com/boinlee/LEKIWI/blob/main/control/infer.py) | [기록 영상 추론](https://github.com/boinlee/XLEROBOT/blob/main/training/infer_recorded_act.py) · [4개 작업 실행](https://github.com/boinlee/XLEROBOT/blob/main/control/run_table_act.py) |
| 실물 시험 | [팔 자세 재생과 마커 인식](https://github.com/boinlee/LEKIWI/blob/main/docs/05-field-tests.md) | [개별 작업과 통합 시험](https://github.com/boinlee/XLEROBOT/blob/main/docs/04-validation-demo.md) |
| 시뮬레이션 | [물류 장면 생성](https://github.com/boinlee/LEKIWI/blob/main/simulation/lekiwi_measured/build_experiment.py) · [동작 검사](https://github.com/boinlee/LEKIWI/blob/main/simulation/check_motion.py) | [카페 장면 생성](https://github.com/boinlee/XLEROBOT/blob/main/simulation/room/build_room.py) · [동작 검사](https://github.com/boinlee/XLEROBOT/blob/main/simulation/check_motion.py) |

## 손짓과 음성으로 물체 선택하기

[Point-to-Tidy 시연 · 55초](https://github.com/boinlee/point-to-tidy/blob/main/demo/demo_instruction_app_robot.mp4)에서 사용자가 가리킨 박스를 선택하고 앱에서 작업 순서를 정하는 흐름을 볼 수 있습니다. 앱 화면과 로봇 촬영본을 연결한 무음 영상입니다.

[앱 소스](https://github.com/boinlee/point-to-tidy) · [검출기 학습](https://github.com/boinlee/point-to-tidy/tree/main/training) · [추가 영상](LINKS.md#point-to-tidy)

## 결과를 읽는 기준

- **LEKIWI**는 Nav2 주행, 3층 적재 동작, 휴대폰 수동 제어 적재를 각각 실물로 시험했습니다([영상](https://youtu.be/1-u5_gQ1Dp0)). 자율주행부터 적재까지 한 번에 이어지는 동작은 추가 검증이 필요합니다.
- **XLEROBOT**은 네 가지 양팔 작업을 실물로 시연했습니다([영상](https://youtu.be/aKuPSh5MUjs)). 행주 집기부터 내려놓기까지는 Nav2 주행과 이어서, 작업대 정리는 다른 날 촬영했습니다. 9단계 전체의 반복 성공률은 측정 전입니다.
- 공개 코드는 개인 장비의 설정과 보정값, 원본 학습 데이터, 가중치를 별도로 준비해야 합니다. [장비 없이 확인할 수 있는 항목](docs/evidence.md)을 먼저 살펴보세요.

2026년 12월 28일 기준 · [LEKIWI 이력](https://github.com/boinlee/LEKIWI/blob/main/TIMELINE.md) · [XLEROBOT 이력](https://github.com/boinlee/XLEROBOT/blob/main/TIMELINE.md)
