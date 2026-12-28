# XLEROBOT · 양팔 카페 테이블 정리

[전체 목록](../README.md) · [GitHub 저장소](https://github.com/boinlee/XLEROBOT) · [개발 이력](https://github.com/boinlee/XLEROBOT/blob/main/TIMELINE.md) · [전체 영상](https://drive.google.com/file/d/1WkwRq0QLvZG1RTKJBfCMkkJisjQOA_9_/view)

행주 집기, 얼룩 닦기, 행주 내려놓기, 분리수거를 실물로 시연했습니다. 행주 집기부터 내려놓기까지는 Nav2 주행과 이어서, 작업대 정리는 다른 날 촬영했습니다. [실물 시연 영상 · 4분 34초](https://youtu.be/aKuPSh5MUjs)

[실물 제어](https://github.com/boinlee/XLEROBOT/tree/main/control) · [학습](https://github.com/boinlee/XLEROBOT/tree/main/training) · [시뮬레이션](https://github.com/boinlee/XLEROBOT/tree/main/simulation) · [검증 자료](https://github.com/boinlee/XLEROBOT/tree/main/results)

| 얼룩 닦기 | 컵과 접시 정리 |
| --- | --- |
| [![얼룩 닦기](https://raw.githubusercontent.com/boinlee/XLEROBOT/main/media/frame-803.png)](https://drive.google.com/file/d/1WkwRq0QLvZG1RTKJBfCMkkJisjQOA_9_/view) | [![컵과 접시 정리](https://raw.githubusercontent.com/boinlee/XLEROBOT/main/media/frame-1725.png)](https://drive.google.com/file/d/1WkwRq0QLvZG1RTKJBfCMkkJisjQOA_9_/view) |

## 영상 구간표

[▶ 전체 영상 · 89초](https://drive.google.com/file/d/1WkwRq0QLvZG1RTKJBfCMkkJisjQOA_9_/view) · [원본 구간표 CSV](https://github.com/boinlee/XLEROBOT/blob/main/results/chapters.csv) · [장면별 설명](https://github.com/boinlee/XLEROBOT/blob/main/LINKS.md)

Isaac Sim 애니메이션입니다. 24fps 기준으로 첫 프레임을 0으로 셉니다.

| 순서 | 장면 | 시작 시각 | 프레임 |
| --- | --- | --- | --- |
| 1 | 행주대 앞으로 이동 | 0.000초 | 0–94 |
| 2 | 왼손으로 집어 오른손에 넘기기 | 3.958초 | 95–399 |
| 3 | 행주 쥔 채 책상 앞으로 | 16.667초 | 400–582 |
| 4 | 얼룩 닦기 | 24.292초 | 583–1024 |
| 5 | 행주 쥔 채 행주대로 | 42.708초 | 1025–1202 |
| 6 | 행주 내려놓기 | 50.125초 | 1203–1455 |
| 7 | 작업대 앞으로 이동 | 60.667초 | 1456–1552 |
| 8 | 쓰레기 → 컵 → 접시 정리 | 64.708초 | 1553–1898 |
| 9 | 대기 자리로 복귀 | 79.125초 | 1899–2135 |

## 주제별 기록

| 주제 | 상세 문서 |
| --- | --- |
| [시뮬레이션과 리더암 매핑](01-simulation-teleoperation.md) | [프로젝트 원문](https://github.com/boinlee/XLEROBOT/blob/main/docs/01-simulation-teleoperation.md) |
| [양팔과 독립 베이스 보드](02-hardware-integration.md) | [프로젝트 원문](https://github.com/boinlee/XLEROBOT/blob/main/docs/02-hardware-integration.md) |
| [시연 수집과 ACT 학습](03-act-control-center.md) | [프로젝트 원문](https://github.com/boinlee/XLEROBOT/blob/main/docs/03-act-control-center.md) |
| [실물 시험과 통합 시나리오](04-validation-demo.md) | [프로젝트 원문](https://github.com/boinlee/XLEROBOT/blob/main/docs/04-validation-demo.md) |
| [새 환경에서 실행 전 점검](05-portability-updates.md) | [프로젝트 원문](https://github.com/boinlee/XLEROBOT/blob/main/docs/05-portability-updates.md) |
| [분리수거 모델 3종 비교](06-models.md) | [프로젝트 원문](https://github.com/boinlee/XLEROBOT/blob/main/docs/06-models.md) |
| [상대 추종과 종료 검사](experiments.md) | [프로젝트 원문](https://github.com/boinlee/XLEROBOT/blob/main/docs/experiments.md) |

## 코드 찾아보기

### 실물 제어

[폴더](https://github.com/boinlee/XLEROBOT/tree/main/control) · [실행 방법과 준비물](https://github.com/boinlee/XLEROBOT/blob/main/control/README.md)

| 기능 | 파일 |
| --- | --- |
| 보드와 베이스 | [configuration.py](https://github.com/boinlee/XLEROBOT/blob/main/control/configuration.py) · [device_guard.py](https://github.com/boinlee/XLEROBOT/blob/main/control/device_guard.py) · [base_kinematics.py](https://github.com/boinlee/XLEROBOT/blob/main/control/base_kinematics.py) |
| 리더와 원격조작 | [leader_tool.py](https://github.com/boinlee/XLEROBOT/blob/main/control/leader_tool.py) · [leader_positions.py](https://github.com/boinlee/XLEROBOT/blob/main/control/leader_positions.py) · [teleop_leaders.py](https://github.com/boinlee/XLEROBOT/blob/main/control/teleop_leaders.py) |
| 팔 제어와 종료 | [arm_teleop_common.py](https://github.com/boinlee/XLEROBOT/blob/main/control/arm_teleop_common.py) · [arm_teleop_host.py](https://github.com/boinlee/XLEROBOT/blob/main/control/arm_teleop_host.py) · [torque_shutdown.py](https://github.com/boinlee/XLEROBOT/blob/main/control/torque_shutdown.py) |
| 에피소드 녹화 | [recording_app.py](https://github.com/boinlee/XLEROBOT/blob/main/control/recording_app.py) · [record_episodes.py](https://github.com/boinlee/XLEROBOT/blob/main/control/record_episodes.py) · [gui_engine.py](https://github.com/boinlee/XLEROBOT/blob/main/control/recording/gui_engine.py) |
| 카메라와 화면 | [pi_camera_stream.py](https://github.com/boinlee/XLEROBOT/blob/main/control/recording/pi_camera_stream.py) · [camera_client.py](https://github.com/boinlee/XLEROBOT/blob/main/control/recording/camera_client.py) · [live_view.py](https://github.com/boinlee/XLEROBOT/blob/main/control/recording/live_view.py) |
| ACT 추론과 실행 | [infer_live_table.py](https://github.com/boinlee/XLEROBOT/blob/main/control/infer_live_table.py) · [run_table_act.py](https://github.com/boinlee/XLEROBOT/blob/main/control/run_table_act.py) |
| 행주와 닦기 | [cloth_observation.py](https://github.com/boinlee/XLEROBOT/blob/main/control/cloth_observation.py) · [wipe_stroke.py](https://github.com/boinlee/XLEROBOT/blob/main/control/wipe_stroke.py) · [stain_completion.py](https://github.com/boinlee/XLEROBOT/blob/main/control/stain_completion.py) |
| 대상과 마스크 | [table_targets.py](https://github.com/boinlee/XLEROBOT/blob/main/control/table_targets.py) · [table_clearing_masks.py](https://github.com/boinlee/XLEROBOT/blob/main/control/table_clearing_masks.py) · [table_trash_masks.py](https://github.com/boinlee/XLEROBOT/blob/main/control/table_trash_masks.py) |
| 분리수거 제어 | [table_sort_control.py](https://github.com/boinlee/XLEROBOT/blob/main/control/table_sort_control.py) · [tray_trash_status.py](https://github.com/boinlee/XLEROBOT/blob/main/control/tray_trash_status.py) |
| 자세 복귀와 테스트 | [return_pose.py](https://github.com/boinlee/XLEROBOT/blob/main/control/recording/return_pose.py) · [test_return_pose.py](https://github.com/boinlee/XLEROBOT/blob/main/control/recording/test_return_pose.py) · [test_torque_shutdown.py](https://github.com/boinlee/XLEROBOT/blob/main/control/test_torque_shutdown.py) |

### 학습

[폴더](https://github.com/boinlee/XLEROBOT/tree/main/training) · [실행 방법과 준비물](https://github.com/boinlee/XLEROBOT/blob/main/training/README.md)

| 기능 | 파일 |
| --- | --- |
| 테이블 라벨 검사 | [label_table_clearing.py](https://github.com/boinlee/XLEROBOT/blob/main/training/label_table_clearing.py) · [verify_table_sort.py](https://github.com/boinlee/XLEROBOT/blob/main/training/verify_table_sort.py) |
| 작업별 ACT | [train_labeled_act.py](https://github.com/boinlee/XLEROBOT/blob/main/training/train_labeled_act.py) · [infer_recorded_act.py](https://github.com/boinlee/XLEROBOT/blob/main/training/infer_recorded_act.py) · [test_features.py](https://github.com/boinlee/XLEROBOT/blob/main/training/test_features.py) |
| 분리수거 입력 비교 | [table_act_variants.py](https://github.com/boinlee/XLEROBOT/blob/main/training/table_act_variants.py) · [train_table_act_variants.sh](https://github.com/boinlee/XLEROBOT/blob/main/training/train_table_act_variants.sh) · [infer_table_act_variant.py](https://github.com/boinlee/XLEROBOT/blob/main/training/infer_table_act_variant.py) |

### 시뮬레이션

[폴더](https://github.com/boinlee/XLEROBOT/tree/main/simulation) · [실행 방법과 준비물](https://github.com/boinlee/XLEROBOT/blob/main/simulation/README.md)

| 기능 | 파일 |
| --- | --- |
| 카페 장면과 양팔 | [build_room.py](https://github.com/boinlee/XLEROBOT/blob/main/simulation/room/build_room.py) · [dimensions.json](https://github.com/boinlee/XLEROBOT/blob/main/simulation/room/dimensions.json) · [arm_ik.py](https://github.com/boinlee/XLEROBOT/blob/main/simulation/room/arm_ik.py) |
| 준비와 실행 | [prepare.py](https://github.com/boinlee/XLEROBOT/blob/main/simulation/prepare.py) · [run.sh](https://github.com/boinlee/XLEROBOT/blob/main/simulation/run.sh) · [run_python.sh](https://github.com/boinlee/XLEROBOT/blob/main/simulation/run_python.sh) |
| 재생과 검사 | [scenario.py](https://github.com/boinlee/XLEROBOT/blob/main/simulation/scenario.py) · [anim.json](https://github.com/boinlee/XLEROBOT/blob/main/simulation/source/room/anim.json) · [check_motion.py](https://github.com/boinlee/XLEROBOT/blob/main/simulation/check_motion.py) |
| 장면 자료 | [필요 파일 목록](https://github.com/boinlee/XLEROBOT/blob/main/simulation/assets.json) · [검사 결과](https://github.com/boinlee/XLEROBOT/blob/main/results/build_report.json) |

실물 제어에는 개인 장비의 보정값과 제어 설정이 필요합니다. 학습에는 자체 데이터와 실험별 초기 모델이 필요합니다. 동작 검사는 외부 장면 파일 없이 실행할 수 있습니다.

[검증 범위](../docs/evidence.md) · [다른 프로젝트](../LEKIWI/README.md)
