# Isaac Sim 물류 시나리오

[전체 목록](../README.md) · [LEKIWI 안내](README.md) · [영상과 코드](../LINKS.md) · [원본 저장소](https://github.com/boinlee/LEKIWI)

상자 담기부터 트레이 파지, 회전과 주행, 정렬, 랙 적재까지 6개 장면으로 구성했습니다. 검사기는 운반 중 팔 자세와 적재 전 베이스 정지 여부를 확인합니다.

## 관련 코드

- [장면 생성](https://github.com/boinlee/LEKIWI/blob/main/simulation/lekiwi_measured/build_experiment.py) · simulation/lekiwi_measured/build_experiment.py
- [하부 홈 파지](https://github.com/boinlee/LEKIWI/blob/main/simulation/lekiwi_measured/grasp_ik.py) · simulation/lekiwi_measured/grasp_ik.py
- [재생](https://github.com/boinlee/LEKIWI/blob/main/simulation/scenario.py) · simulation/scenario.py
- [동작 검사](https://github.com/boinlee/LEKIWI/blob/main/simulation/check_motion.py) · simulation/check_motion.py

[상세 기록 열기](https://github.com/boinlee/LEKIWI/blob/main/docs/04-simulation.md) · [시뮬레이션 영상 구간표](README.md#영상-구간표)
