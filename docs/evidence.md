# 검증 범위와 재현 방법

[전체 목록](../README.md) · [코드와 영상](../LINKS.md) · [진행 기록](../TIMELINE.md)

## 2026년 12월 21일 오프라인 검사

| 프로젝트 | 코드 시험 | 시뮬레이션 동작 검사 |
| --- | --- | --- |
| [LEKIWI](https://github.com/boinlee/LEKIWI) | [팔 제어 6건](https://github.com/boinlee/LEKIWI/blob/main/control/test_arm.py) · [검출과 추적 10건](https://github.com/boinlee/LEKIWI/tree/main/training/bbox) · [YOLO-ACT 5건](https://github.com/boinlee/LEKIWI/blob/main/training/yolo_act/test_spatial.py) 통과 | [1,260프레임 · 52.5초](https://github.com/boinlee/LEKIWI/blob/main/simulation/check_motion.py) |
| [XLEROBOT](https://github.com/boinlee/XLEROBOT) | [토크 해제 5건](https://github.com/boinlee/XLEROBOT/blob/main/control/test_torque_shutdown.py) · [자세 복귀 9건](https://github.com/boinlee/XLEROBOT/blob/main/control/recording/test_return_pose.py) · [학습 특징 3건](https://github.com/boinlee/XLEROBOT/blob/main/training/test_features.py) 통과 | [2,136프레임 · 89초](https://github.com/boinlee/XLEROBOT/blob/main/simulation/check_motion.py) |

XLEROBOT은 임시 데이터로 12축 상태·행동과 H.264 영상을 저장하고 수집을 재개한 뒤 다시 읽는 [에피소드 자가 검사](https://github.com/boinlee/XLEROBOT/blob/main/control/record_episodes.py)도 통과했습니다. 위 검사에서는 모터를 구동하거나 모델을 새로 학습하지 않았습니다.

## 장비 없이 동작 검사하기

두 저장소에서 같은 명령을 사용합니다. 확인할 프로젝트를 내려받고 해당 저장소의 최상위 폴더에서 Python 3.10 이상으로 실행하세요.

~~~bash
python3 simulation/check_motion.py
~~~

- **LEKIWI**는 운반 중 팔 자세와 집게 벌림, 적재 전 베이스 정지를 검사합니다. [실행 안내](https://github.com/boinlee/LEKIWI/blob/main/simulation/README.md) · [장면 검사 결과](https://github.com/boinlee/LEKIWI/blob/main/results/experiment_verification.json)
- **XLEROBOT**은 양쪽 집게 위치 정보, 정리 대상의 이동과 마지막 복귀 지점을 확인합니다. [실행 안내](https://github.com/boinlee/XLEROBOT/blob/main/simulation/README.md) · [장면 생성 결과](https://github.com/boinlee/XLEROBOT/blob/main/results/build_report.json)

동작 검사는 저장된 궤적만 사용합니다. Isaac Sim에서 전체 장면을 다시 재생하려면 별도 장면 파일과 호환되는 실행 환경이 필요합니다.

[LEKIWI 검증 자료](https://github.com/boinlee/LEKIWI/blob/main/results/README.md) · [XLEROBOT 검증 자료](https://github.com/boinlee/XLEROBOT/blob/main/results/README.md)

## 실물 기록을 해석하는 기준

| 자료 | 확인할 수 있는 것 | 추가 검증이 필요한 것 |
| --- | --- | --- |
| [LEKIWI 실물 기록](https://github.com/boinlee/LEKIWI/blob/main/docs/05-field-tests.md) | Nav2 주행, 3층 적재 동작, 휴대폰 수동 제어 적재, 마커 인식 | 자율주행부터 선반 안착까지 이어지는 전체 과정 |
| [XLEROBOT 실물 기록](https://github.com/boinlee/XLEROBOT/blob/main/docs/04-validation-demo.md) | 네 가지 양팔 작업, 행주 작업과 주행을 이은 연속 동작 | 9단계 전체의 연속 동작과 반복 성공률 |
| [단일 팔 좌표 실험](https://github.com/boinlee/LEKIWI/blob/main/docs/experiments.md) · [양팔 입력 비교](https://github.com/boinlee/XLEROBOT/blob/main/docs/06-models.md) | 기록된 관측에 대한 모델의 출력과 입력 구성 | 실제 환경에서의 반복 성공률 |

실제 구동 전에는 [LEKIWI 설정](https://github.com/boinlee/LEKIWI/blob/main/control/README.md) 또는 [XLEROBOT 설정](https://github.com/boinlee/XLEROBOT/blob/main/control/README.md)에 따라 로봇의 관절 단위, 보정, 이동 범위와 비상정지 수단을 확인하세요. 공개용으로 수정한 제어 코드는 실물에서 다시 검증하지 않았습니다.
