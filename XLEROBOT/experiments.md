# 상대 추종과 종료 검사

[전체 목록](../README.md) · [XLEROBOT 안내](README.md) · [영상과 코드](../LINKS.md) · [원본 저장소](https://github.com/boinlee/XLEROBOT)

팔로워는 시작 자세를 기준으로 리더의 상대 이동을 따라갑니다. 통신 중단이나 일부 모터의 응답 누락이 발생하면 남은 관절의 종료 상태도 확인합니다.

## 관련 코드

- [원격조작](https://github.com/boinlee/XLEROBOT/blob/main/control/teleop_leaders.py) · control/teleop_leaders.py
- [상대 목표 계산](https://github.com/boinlee/XLEROBOT/blob/main/control/arm_teleop_common.py) · control/arm_teleop_common.py
- [자세 복귀 시험](https://github.com/boinlee/XLEROBOT/blob/main/control/recording/test_return_pose.py) · control/recording/test_return_pose.py

[상세 기록 열기](https://github.com/boinlee/XLEROBOT/blob/main/docs/experiments.md) · [시뮬레이션 영상 구간표](README.md#영상-구간표)
