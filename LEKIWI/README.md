# LEKIWI · 단일 팔 물류 자동화

[전체 목록](../README.md) · [GitHub 저장소](https://github.com/boinlee/LEKIWI) · [개발 이력](https://github.com/boinlee/LEKIWI/blob/main/TIMELINE.md) · [전체 영상](https://drive.google.com/file/d/1kcQWf-_HEkCNpVWINOlIS3XsZzBLTjvk/view)

박스를 담은 트레이를 한 팔로 들어 랙에 놓습니다. Nav2 주행, 3층 적재 동작, 휴대폰 수동 제어 적재를 각각 실물로 시험했고 자율주행부터 적재까지의 연속 실물 검증은 남아 있습니다. [휴대폰 앱 시연 영상 · 1분 54초](https://youtu.be/1-u5_gQ1Dp0)

[실물 제어](https://github.com/boinlee/LEKIWI/tree/main/control) · [학습](https://github.com/boinlee/LEKIWI/tree/main/training) · [시뮬레이션](https://github.com/boinlee/LEKIWI/tree/main/simulation) · [검증 자료](https://github.com/boinlee/LEKIWI/tree/main/results)

| 트레이 파지 | 랙 적재 |
| --- | --- |
| [![트레이 파지](https://raw.githubusercontent.com/boinlee/LEKIWI/main/media/frame-456.png)](https://drive.google.com/file/d/1kcQWf-_HEkCNpVWINOlIS3XsZzBLTjvk/view) | [![랙 적재](https://raw.githubusercontent.com/boinlee/LEKIWI/main/media/frame-1142.png)](https://drive.google.com/file/d/1kcQWf-_HEkCNpVWINOlIS3XsZzBLTjvk/view) |

## 영상 구간표

[▶ 전체 영상 · 52.5초](https://drive.google.com/file/d/1kcQWf-_HEkCNpVWINOlIS3XsZzBLTjvk/view) · [원본 구간표 CSV](https://github.com/boinlee/LEKIWI/blob/main/results/chapters.csv) · [장면별 설명](https://github.com/boinlee/LEKIWI/blob/main/LINKS.md)

Isaac Sim 애니메이션입니다. 24fps 기준으로 첫 프레임을 0으로 셉니다.

| 순서 | 장면 | 시작 시각 | 프레임 |
| --- | --- | --- | --- |
| 1 | 바닥 박스를 트레이에 담기 | 0.000초 | 0–347 |
| 2 | 트레이 밑 홈 파지·들기 | 14.500초 | 348–564 |
| 3 | 제자리 180° 회전 | 23.542초 | 565–708 |
| 4 | 랙 방향 주행 | 29.542초 | 709–905 |
| 5 | ArUco 정렬·24cm 정지 | 37.750초 | 906–1025 |
| 6 | 24cm 베이스 고정 후 단층 랙 적재 | 42.750초 | 1026–1259 |

## 주제별 기록

| 주제 | 상세 문서 |
| --- | --- |
| [연결과 ROS 2 이동](01-connection-navigation.md) | [프로젝트 원문](https://github.com/boinlee/LEKIWI/blob/main/docs/01-connection-navigation.md) |
| [티칭 자세 재생과 ArUco 비교](02-rack-rulebase.md) | [프로젝트 원문](https://github.com/boinlee/LEKIWI/blob/main/docs/02-rack-rulebase.md) |
| [단일 팔 학습과 물체 선택](03-learning-vision.md) | [프로젝트 원문](https://github.com/boinlee/LEKIWI/blob/main/docs/03-learning-vision.md) |
| [Isaac Sim 물류 시나리오](04-simulation.md) | [프로젝트 원문](https://github.com/boinlee/LEKIWI/blob/main/docs/04-simulation.md) |
| [단일 팔 실물 시험](05-field-tests.md) | [프로젝트 원문](https://github.com/boinlee/LEKIWI/blob/main/docs/05-field-tests.md) |
| [박스 추적과 좌표 입력 비교](experiments.md) | [프로젝트 원문](https://github.com/boinlee/LEKIWI/blob/main/docs/experiments.md) |

## 코드 찾아보기

### 실물 제어

[폴더](https://github.com/boinlee/LEKIWI/tree/main/control) · [실행 방법과 준비물](https://github.com/boinlee/LEKIWI/blob/main/control/README.md)

| 기능 | 파일 |
| --- | --- |
| 팔 상태와 명령 제한 | [arm.py](https://github.com/boinlee/LEKIWI/blob/main/control/arm.py) · [infer.py](https://github.com/boinlee/LEKIWI/blob/main/control/infer.py) · [test_arm.py](https://github.com/boinlee/LEKIWI/blob/main/control/test_arm.py) |
| 티칭과 마커 | [replay.py](https://github.com/boinlee/LEKIWI/blob/main/control/replay.py) · [station_reference.py](https://github.com/boinlee/LEKIWI/blob/main/control/station_reference.py) |

### 학습

[폴더](https://github.com/boinlee/LEKIWI/tree/main/training) · [실행 방법과 준비물](https://github.com/boinlee/LEKIWI/blob/main/training/README.md)

| 기능 | 파일 |
| --- | --- |
| RGB ACT | [train_rgb_act.py](https://github.com/boinlee/LEKIWI/blob/main/training/train_rgb_act.py) |
| 박스 검출 | [detector.py](https://github.com/boinlee/LEKIWI/blob/main/training/bbox/detector.py) · [bench_detector.py](https://github.com/boinlee/LEKIWI/blob/main/training/bbox/bench_detector.py) · [build_dataset.py](https://github.com/boinlee/LEKIWI/blob/main/training/bbox/build_dataset.py) |
| 주석과 데이터 검사 | [refine_annotations.py](https://github.com/boinlee/LEKIWI/blob/main/training/bbox/refine_annotations.py) · [verify_dataset.py](https://github.com/boinlee/LEKIWI/blob/main/training/bbox/verify_dataset.py) · [make_review.py](https://github.com/boinlee/LEKIWI/blob/main/training/bbox/make_review.py) |
| 대상 추적 | [target_tracker.py](https://github.com/boinlee/LEKIWI/blob/main/training/bbox/target_tracker.py) · [build_target_dataset.py](https://github.com/boinlee/LEKIWI/blob/main/training/bbox/build_target_dataset.py) · [verify_target_dataset.py](https://github.com/boinlee/LEKIWI/blob/main/training/bbox/verify_target_dataset.py) |
| 추적 비교 | [train_act.py](https://github.com/boinlee/LEKIWI/blob/main/training/bbox/train_act.py) · [repeat_target_experiment.py](https://github.com/boinlee/LEKIWI/blob/main/training/bbox/repeat_target_experiment.py) · [summarize_target_experiment.py](https://github.com/boinlee/LEKIWI/blob/main/training/bbox/summarize_target_experiment.py) · [make_target_review.py](https://github.com/boinlee/LEKIWI/blob/main/training/bbox/make_target_review.py) |
| 검출·추적 테스트 | [test_pipeline.py](https://github.com/boinlee/LEKIWI/blob/main/training/bbox/test_pipeline.py) · [test_target_tracker.py](https://github.com/boinlee/LEKIWI/blob/main/training/bbox/test_target_tracker.py) |
| ACT·SmolVLA 준비 | [check_environment.py](https://github.com/boinlee/LEKIWI/blob/main/training/native_act/check_environment.py) · [prepare_act_init.py](https://github.com/boinlee/LEKIWI/blob/main/training/native_act/prepare_act_init.py) · [preflight.sh](https://github.com/boinlee/LEKIWI/blob/main/training/native_act/preflight.sh) |
| ACT·SmolVLA 학습 | [run_pipeline.sh](https://github.com/boinlee/LEKIWI/blob/main/training/native_act/run_pipeline.sh) · [train_policy.py](https://github.com/boinlee/LEKIWI/blob/main/training/native_act/train_policy.py) |
| 공간 특징 학습 | [train.py](https://github.com/boinlee/LEKIWI/blob/main/training/spatial/train.py) · [engine.py](https://github.com/boinlee/LEKIWI/blob/main/training/spatial/engine.py) · [augmentation.py](https://github.com/boinlee/LEKIWI/blob/main/training/spatial/augmentation.py) |
| 공간 특징 모델 | [configuration_act_spatial.py](https://github.com/boinlee/LEKIWI/blob/main/training/spatial/act_spatial/configuration_act_spatial.py) · [modeling_act_spatial.py](https://github.com/boinlee/LEKIWI/blob/main/training/spatial/act_spatial/modeling_act_spatial.py) |
| 공간 특징 평가 | [evaluate.py](https://github.com/boinlee/LEKIWI/blob/main/training/spatial/evaluate.py) · [test_experiment.py](https://github.com/boinlee/LEKIWI/blob/main/training/spatial/test_experiment.py) |
| YOLO 데이터와 검출 | [train_detector.py](https://github.com/boinlee/LEKIWI/blob/main/training/yolo_act/train_detector.py) · [build_yolo_dataset.py](https://github.com/boinlee/LEKIWI/blob/main/training/yolo_act/build_yolo_dataset.py) |
| YOLO-ACT 실험 | [train.sh](https://github.com/boinlee/LEKIWI/blob/main/training/yolo_act/train.sh) · [run_suite.py](https://github.com/boinlee/LEKIWI/blob/main/training/yolo_act/run_suite.py) · [test_spatial.py](https://github.com/boinlee/LEKIWI/blob/main/training/yolo_act/test_spatial.py) |
| YOLO-ACT 확장 | [configuration_act_spatial_bbox.py](https://github.com/boinlee/LEKIWI/blob/main/training/yolo_act/lerobot_policy_act_spatial_bbox/configuration_act_spatial_bbox.py) · [modeling_act_spatial_bbox.py](https://github.com/boinlee/LEKIWI/blob/main/training/yolo_act/lerobot_policy_act_spatial_bbox/modeling_act_spatial_bbox.py) · [processor_act_spatial_bbox.py](https://github.com/boinlee/LEKIWI/blob/main/training/yolo_act/lerobot_policy_act_spatial_bbox/processor_act_spatial_bbox.py) |
| 패키지 구성 | [공간 ACT 내보내기](https://github.com/boinlee/LEKIWI/blob/main/training/spatial/act_spatial/__init__.py) · [YOLO-ACT 내보내기](https://github.com/boinlee/LEKIWI/blob/main/training/yolo_act/lerobot_policy_act_spatial_bbox/__init__.py) · [설치 설정](https://github.com/boinlee/LEKIWI/blob/main/training/yolo_act/pyproject.toml) · [라이선스](https://github.com/boinlee/LEKIWI/blob/main/training/spatial/LICENSE) |

### 시뮬레이션

[폴더](https://github.com/boinlee/LEKIWI/tree/main/simulation) · [실행 방법과 준비물](https://github.com/boinlee/LEKIWI/blob/main/simulation/README.md)

| 기능 | 파일 |
| --- | --- |
| 장면과 치수 | [build_experiment.py](https://github.com/boinlee/LEKIWI/blob/main/simulation/lekiwi_measured/build_experiment.py) · [dimensions.json](https://github.com/boinlee/LEKIWI/blob/main/simulation/lekiwi_measured/dimensions.json) |
| 역기구학과 파지 | [arm_ik.py](https://github.com/boinlee/LEKIWI/blob/main/simulation/room/arm_ik.py) · [grasp_ik.py](https://github.com/boinlee/LEKIWI/blob/main/simulation/lekiwi_measured/grasp_ik.py) |
| 준비와 실행 | [prepare.py](https://github.com/boinlee/LEKIWI/blob/main/simulation/prepare.py) · [run.sh](https://github.com/boinlee/LEKIWI/blob/main/simulation/run.sh) · [run_python.sh](https://github.com/boinlee/LEKIWI/blob/main/simulation/run_python.sh) |
| 재생과 검사 | [scenario.py](https://github.com/boinlee/LEKIWI/blob/main/simulation/scenario.py) · [anim.json](https://github.com/boinlee/LEKIWI/blob/main/simulation/source/lekiwi_measured/anim.json) · [check_motion.py](https://github.com/boinlee/LEKIWI/blob/main/simulation/check_motion.py) |
| 장면 자료 | [필요 파일 목록](https://github.com/boinlee/LEKIWI/blob/main/simulation/assets.json) · [검사 결과](https://github.com/boinlee/LEKIWI/blob/main/results/experiment_verification.json) |

실물 제어에는 개인 장비의 보정값과 제어 설정이 필요합니다. 학습에는 자체 데이터와 실험별 초기 모델이 필요합니다. 동작 검사는 외부 장면 파일 없이 실행할 수 있습니다.

[검증 범위](../docs/evidence.md) · [다른 프로젝트](../XLEROBOT/README.md)
