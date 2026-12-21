# 시뮬레이션과 리더암 매핑

[전체 목록](../README.md) · [XLEROBOT 안내](README.md) · [영상과 코드](../LINKS.md) · [원본 저장소](https://github.com/boinlee/XLEROBOT)

실물 리더 두 대의 관절 입력을 가상 양팔에 연결해 좌우 방향과 손목 영점을 점검했습니다. 최종 카페 영상은 시간에 따라 움직임을 재생하는 9개 장면으로 구성했습니다.

## 관련 코드

- [리더 관절 변환](https://github.com/boinlee/XLEROBOT/blob/main/control/leader_positions.py) · control/leader_positions.py
- [카페 장면 생성](https://github.com/boinlee/XLEROBOT/blob/main/simulation/room/build_room.py) · simulation/room/build_room.py
- [양팔 역기구학](https://github.com/boinlee/XLEROBOT/blob/main/simulation/room/arm_ik.py) · simulation/room/arm_ik.py

[상세 기록 열기](https://github.com/boinlee/XLEROBOT/blob/main/docs/01-simulation-teleoperation.md) · [시뮬레이션 영상 구간표](README.md#영상-구간표)
