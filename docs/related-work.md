# 관련 비전 실험과 발표 자료

[전체 목록](../README.md) · [영상 모음](../LINKS.md)

## Point-to-Tidy

손짓과 음성으로 상자와 트레이를 선택하고 작업 순서를 정하는 앱입니다. YOLO11n으로 상자와 트레이 두 종류를 검출하도록 학습했습니다. 같은 에피소드의 프레임이 훈련과 검증에 동시에 들어가지 않도록 나눴습니다.

| 단계 | 공개 자료 |
| --- | --- |
| 지시 인식 | [손짓](https://github.com/boinlee/point-to-tidy/blob/main/gesture.py) · [음성](https://github.com/boinlee/point-to-tidy/blob/main/voice.py) · [입력 처리](https://github.com/boinlee/point-to-tidy/blob/main/point_tidy.py) |
| 물체 검출 | [학습과 검증](https://github.com/boinlee/point-to-tidy/tree/main/training) · [검출기 학습 코드](https://github.com/boinlee/point-to-tidy/blob/main/training/original/train_detector.py) |
| 작업 순서 | [순서 편집](https://github.com/boinlee/point-to-tidy/blob/main/order_plan.py) · [화면 구성](https://github.com/boinlee/point-to-tidy/blob/main/app_view.py) |
| 촬영본 분석 | [영상 처리](https://github.com/boinlee/point-to-tidy/tree/main/video_processing) · [손짓과 음성 인식](https://github.com/boinlee/point-to-tidy/blob/main/video_processing/recognize_multimodal.py) |
| 결과 | [55초 대표 영상](https://github.com/boinlee/point-to-tidy/blob/main/demo/demo_instruction_app_robot.mp4) · [장면별 공개 영상](../LINKS.md#point-to-tidy) |

앱에서 순서를 저장하는 단계와 실제 로봇에 명령을 전달하는 단계는 구분합니다. [카메라 처리 설명](https://github.com/boinlee/point-to-tidy/blob/main/CAMERA_STUDIO.md)에서 구현 범위를 확인할 수 있습니다.

## 별도 실험

- **계절 변환과 2.5D 표현** — LoRA와 ControlNet을 사용해 계절 변환을 비교하고 깊이 추정 결과로 정지 이미지에 카메라 움직임을 적용했습니다.
- **객체 검출 비교** — YOLO 계열의 학습 설정과 클래스별 임계값, 분할 추론과 후처리에 따른 차이를 비교했습니다. Point-to-Tidy의 박스 검출과 별도의 실험입니다.
- **발표와 기록** — 자막과 작업별 영상 구간을 정리하고 실물 시험과 시뮬레이션에서 각각 확인한 내용을 구분했습니다. [두 로봇의 공개 영상과 코드](../LINKS.md)에서 볼 수 있습니다.
- **환경 관리** — 학습 데이터·모델 백업과 실행 환경 점검 절차를 정리했습니다. [다른 환경에서 확인할 항목](../XLEROBOT/05-portability-updates.md)을 참고하세요.
