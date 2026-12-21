# 모델 구축·양팔 텔레오퍼레이션·카페 애니메이션

[XLEROBOT 목록](README.md)

## 2026-10-23 리더암 텔레오퍼레이션

- XLeRobot 모델과 LeKiwi·트롤리 외형을 Isaac Sim에 구성.
- 7축 모델을 보존하고 기본 SO-101 양팔 모델을 별도 제작.
- USB 리더암 2대 → 관절값 변환·보정 → localhost UDP → 시뮬 양팔 목표값 경로 구현.
- 관절별 영점·방향·한계와 mock 송신, 양팔 매핑 점검.
- 기본 집게 방향·좌우 반전·한쪽 팔 미동작·왼손목 roll 영점 문제 수정.
- 테이블·큐브·컵 배치, 접촉 설정 조정과 물체 초기화 추가.

실제 리더암을 이용한 양팔 연결과 관절 추종 기록이 있습니다. 당시 팔로워는 시뮬 모델이었으며 실제 팔로워 파지 시험이 아닙니다. 파지 관통 완화 효과·TCP 정확도·정밀 픽앤플레이스 성공은 미검증입니다.

## 12월 시나리오·렌더링

12월 12일 20초 소개 애니메이션과 HTML·Markdown·Notion 가져오기 자료, USDZ를 제작했습니다. 이후 실측 카페 환경을 반영해 **9단계·89초·1080p·24fps** 최종 영상으로 확장했습니다.

행주대 이동 → 왼손 집기·오른손 인계 → 책상 이동 → 닦기 → 행주대 복귀 → 내려놓기 → 작업대 이동 → 쓰레기·컵·접시 정리 → 대기 위치 복귀 순서입니다.

## 코드·영상

- [XLeRobot 외부 원본](https://github.com/Vector-Wangel/XLeRobot)
- [기본 SO-101 모델 외부 원본](https://github.com/TheRobotStudio/SO-ARM100)
- [프로젝트 씬 생성·재생 코드 ZIP](https://drive.google.com/file/d/1PREriJq9SabPg99nZ_qn19AwPmGO5p1Q/view): `room/build_room.py`, `room/dimensions.json`, `scenario.py`, `arm_replays/play.py`, `room_scene.usda` 포함.
- [최종 전체 영상](https://drive.google.com/file/d/1WkwRq0QLvZG1RTKJBfCMkkJisjQOA_9_/view)
- [작업별·관절 참고 영상 ZIP](https://drive.google.com/file/d/1xHW5EbShCA7xhlTg9hFpQZj38LytEG7b/view)

10월의 실시간 리더 브리지 로컬 수정본 공개 링크는 미확인입니다. 12월 최종 영상은 시간 기반 Xform 애니메이션이며 실시간 텔레옵·접촉 물리·정책 성공률을 보여 주는 시험 영상은 아닙니다.
