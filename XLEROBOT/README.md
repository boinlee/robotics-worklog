# XLEROBOT — 양팔 카페 테이블 정리

[전체 목록](../README.md) · [코드·영상 링크](../LINKS.md)

SO-101 양팔과 LeKiwi 이동 베이스를 통합하고, 행주·얼룩·쓰레기·컵·접시를 다루는 카페 정리 작업을 구성했습니다.

## 작업 목록

1. [시뮬레이션·리더암 텔레오퍼레이션](01-simulation-teleoperation.md)
2. [실물 보정·양팔/베이스 통합·부팅 환경](02-hardware-integration.md)
3. [데이터 수집·ACT 학습·제어센터](03-act-control-center.md)
4. [실물 시험·통합 시연 결과](04-validation-demo.md)
5. [다른 PC 이관·12월 21일 Ubuntu 업데이트](05-portability-updates.md)

## 대표 결과

| 항목 | 확인 결과 |
| --- | --- |
| 텔레옵 | 실제 리더암 2대 → Isaac Sim 양팔 관절 추종 기록 |
| 정책 | 행주 집기·내려놓기·얼룩 닦기·분리수거 ACT 연동 |
| 실물 | 12월 17일 네 작업 실행, 마지막 닦기 시험에서 3초 연속 얼룩 미검출 |
| 통합 | 주행·정렬·팔 작업 17단계 모의 실행 통과; 전체 실물 시연 미실행 |
| 시각화 | 실측 카페 9단계·89초 애니메이션 |

## 바로가기

- [XLEROBOT 최종 시뮬레이션 영상 · 1080p](https://drive.google.com/file/d/1WkwRq0QLvZG1RTKJBfCMkkJisjQOA_9_/view)
- [씬 생성 코드·동작 데이터·실행 패키지](https://drive.google.com/file/d/1PREriJq9SabPg99nZ_qn19AwPmGO5p1Q/view)
- [XLeRobot 외부 원본](https://github.com/Vector-Wangel/XLeRobot)
- [SO-101 모델 외부 원본](https://github.com/TheRobotStudio/SO-ARM100)
- [LeRobot 외부 원본](https://github.com/huggingface/lerobot)

로봇 제어센터의 최신 로컬 수정본은 별도의 공개 GitHub URL이 확인되지 않았습니다. 원본 링크와 시뮬레이션 코드 패키지를 실물 실행기 전체 소스로 해석하지 않습니다.
