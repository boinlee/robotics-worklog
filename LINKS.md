# 코드와 영상

[전체 목록](README.md) · [진행 기록](TIMELINE.md) · [검증 기준](docs/evidence.md)

## 로봇 영상

| 프로젝트 | 전체 영상 | 장면 찾기 | 동작 확인 |
| --- | --- | --- | --- |
| [LEKIWI](https://github.com/boinlee/LEKIWI) | [▶ 트레이 운반과 랙 적재 · 52.5초](https://drive.google.com/file/d/1kcQWf-_HEkCNpVWINOlIS3XsZzBLTjvk/view) | [6개 장면과 프레임](LEKIWI/README.md#영상-구간표) | [검사 코드](https://github.com/boinlee/LEKIWI/blob/main/simulation/check_motion.py) · [결과](https://github.com/boinlee/LEKIWI/blob/main/results/experiment_verification.json) |
| [XLEROBOT](https://github.com/boinlee/XLEROBOT) | [▶ 행주 작업과 테이블 정리 · 89초](https://drive.google.com/file/d/1WkwRq0QLvZG1RTKJBfCMkkJisjQOA_9_/view) | [9개 장면과 프레임](XLEROBOT/README.md#영상-구간표) | [검사 코드](https://github.com/boinlee/XLEROBOT/blob/main/simulation/check_motion.py) · [결과](https://github.com/boinlee/XLEROBOT/blob/main/results/build_report.json) |

두 영상은 1080p·24fps Isaac Sim 애니메이션입니다. LEKIWI의 트레이 파지는 14.5초, 랙 적재는 42.75초에 시작합니다. XLEROBOT의 닦기는 24.292초, 분리수거는 64.708초부터 볼 수 있습니다.

## 코드와 실행 안내

| 구분 | LEKIWI | XLEROBOT |
| --- | --- | --- |
| 실물 제어 | [관측·팔 동작·자세 재생](https://github.com/boinlee/LEKIWI/tree/main/control) | [양팔 원격조작·녹화·실행](https://github.com/boinlee/XLEROBOT/tree/main/control) |
| 학습 | [ACT·SmolVLA·YOLO-ACT](https://github.com/boinlee/LEKIWI/tree/main/training) | [작업별 ACT·분리수거 비교](https://github.com/boinlee/XLEROBOT/tree/main/training) |
| 시뮬레이션 | [물류 장면과 재생](https://github.com/boinlee/LEKIWI/tree/main/simulation) | [카페 장면과 재생](https://github.com/boinlee/XLEROBOT/tree/main/simulation) |
| 기능별 소스 파일 | [단일 팔 코드 목록](LEKIWI/README.md#코드-찾아보기) | [양팔 코드 목록](XLEROBOT/README.md#코드-찾아보기) |
| 검증과 결과 | [실물 시험](https://github.com/boinlee/LEKIWI/blob/main/docs/05-field-tests.md) · [좌표 실험](https://github.com/boinlee/LEKIWI/blob/main/docs/experiments.md) | [실물 시험](https://github.com/boinlee/XLEROBOT/blob/main/docs/04-validation-demo.md) · [모델 비교](https://github.com/boinlee/XLEROBOT/blob/main/docs/06-models.md) |

## Point-to-Tidy

[프로젝트](https://github.com/boinlee/point-to-tidy) · [카메라 처리 설명](https://github.com/boinlee/point-to-tidy/blob/main/CAMERA_STUDIO.md) · [검출기 학습](https://github.com/boinlee/point-to-tidy/tree/main/training) · [영상 인식과 렌더링](https://github.com/boinlee/point-to-tidy/tree/main/video_processing)

대표 시연은 지시, 앱 화면, 로봇 촬영본을 이어 붙인 55초 무음 영상입니다. 작업 순서 변경 영상은 앱 조작을 보여 줍니다. 동일한 파일이 여러 폴더에 있는 경우 한 번만 연결했습니다.

| 영상 | 공개 파일 |
| --- | --- |
| 지시부터 앱과 로봇 촬영본까지 | [MP4 열기](https://github.com/boinlee/point-to-tidy/blob/main/demo/demo_instruction_app_robot.mp4) |
| 휴대폰 지시 장면 | [MP4 열기](https://github.com/boinlee/point-to-tidy/blob/main/web/media/phone.mp4) |
| 정면 카메라 인식 표시 | [MP4 열기](https://github.com/boinlee/point-to-tidy/blob/main/web/media/front.mp4) |
| 작업 순서 변경 화면 | [MP4 열기](https://github.com/boinlee/point-to-tidy/blob/main/web/media/order_change.mp4) |
| 로봇 정리 영상 | [MP4 열기](https://github.com/boinlee/point-to-tidy/blob/main/web/media/robot.mp4) |
| 로봇 정리 인식 표시 | [MP4 열기](https://github.com/boinlee/point-to-tidy/blob/main/submission/03_%EA%B2%B0%EA%B3%BC%EB%8D%B0%EB%AA%A8_%EC%A0%9C%EC%B6%9C%EC%9A%A9/%EA%B2%B0%EA%B3%BC%EB%8D%B0%EB%AA%A8_%EB%A1%9C%EB%B4%87%EC%A0%95%EB%A6%AC%EC%98%81%EC%83%81_%EC%9D%B8%EC%8B%9D%EC%98%A4%EB%B2%84%EB%A0%88%EC%9D%B4.mp4) |
| 손짓·음성 인식 결과 | [MP4 열기](https://github.com/boinlee/point-to-tidy/blob/main/web/media/final_multimodal.mp4) |
| 물체를 담아 달라는 지시 | [MP4 열기](https://github.com/boinlee/point-to-tidy/blob/main/%EC%9D%B4%EA%B1%B0%20%EB%8B%B4%EC%95%84%EC%A4%98%20%EC%98%81%EC%83%81.mp4) |

[앱 실행](https://github.com/boinlee/point-to-tidy/blob/main/point_tidy.py) · [손짓](https://github.com/boinlee/point-to-tidy/blob/main/gesture.py) · [음성](https://github.com/boinlee/point-to-tidy/blob/main/voice.py) · [대상 표시](https://github.com/boinlee/point-to-tidy/blob/main/highlight.py) · [순서 계획](https://github.com/boinlee/point-to-tidy/blob/main/order_plan.py) · [웹 화면](https://github.com/boinlee/point-to-tidy/blob/main/web_server.py)

## 참고한 공개 프로젝트

[LeRobot](https://github.com/huggingface/lerobot) · [XLeRobot](https://github.com/Vector-Wangel/XLeRobot) · [SO-101](https://github.com/TheRobotStudio/SO-ARM100) · [YOLO-ACT](https://github.com/roboseasy/YOLO-ACT)

로봇 모델과 학습 프레임워크의 사용 조건은 각 원본 저장소에서 확인할 수 있습니다.
