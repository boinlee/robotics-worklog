# LEKIWI — 단일 팔 물류 자동화

[전체 목록](../README.md) · [코드·영상 링크](../LINKS.md)

박스를 트레이에 담고, 트레이를 들어 이동한 뒤 ArUco 기준으로 랙 앞에 정렬하고 적재하는 프로젝트입니다.

## 작업 목록

1. [연결 복구·ROS 2·자율주행·교육](01-connection-navigation.md)
2. [랙 적재 룰베이스·티칭 앱·ArUco](02-rack-rulebase.md)
3. [ACT·SmolVLA·YOLO·Point-to-Tidy](03-learning-vision.md)
4. [Isaac Sim 물류 시나리오](04-simulation.md)

## 대표 결과

| 항목 | 확인 결과 |
| --- | --- |
| 연결 | Physical Labs 연결 복구 기록, AP·SSH·ROS·카메라 점검 |
| 룰베이스 | 2026-11-26 랙 3층 10단계 실물 실행 1회에서 단계별 도착 확인 |
| 비전 앱 | 손짓·음성 대상 선택, 윤곽 강조, 트레이 내부 개수 표시 |
| 시뮬레이션 | 바닥 트레이 → 이동 → 정렬 → 단층 랙 적재, 52.5초 |

## 바로가기

- [LEKIWI 전체 시뮬레이션 영상 · 1080p · 파지 수정 v4](https://drive.google.com/file/d/1kcQWf-_HEkCNpVWINOlIS3XsZzBLTjvk/view)
- [씬 생성 코드·모델·동작 데이터를 포함한 Isaac Sim 패키지](https://drive.google.com/file/d/1PREriJq9SabPg99nZ_qn19AwPmGO5p1Q/view)
- [Point-to-Tidy 개인 프로젝트 코드](https://github.com/boinlee/point-to-tidy)
- [Point-to-Tidy 공개 시연 영상](https://github.com/boinlee/point-to-tidy/blob/main/demo/demo_instruction_app_robot.mp4)
- [YOLO-ACT 외부 원본](https://github.com/roboseasy/YOLO-ACT)
- [물류 자동화 교육 저장소](https://github.com/roboseasy-members/Logistics-Automation-Hyundai)

랙 편집 앱과 Physical Labs 로컬 수정본의 공개 코드 URL은 확인되지 않았습니다. 위 외부 원본 링크를 해당 수정본의 공개 저장소로 간주하지 않습니다.
