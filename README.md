# Robotics Worklog

**LEKIWI 물류 자동화와 XLEROBOT 양팔 테이블 정리 프로젝트의 작업 기록입니다.**

2026년 10월부터 12월 21일까지 이 개발 PC에 남아 있는 코드, 실험 문서, 실행 로그, Codex·Claude 대화를 바탕으로 정리했습니다. 작성 기준일은 **2026-12-21 KST**입니다. 삭제된 기록과 다른 기기에서만 수행한 작업은 포함되지 않을 수 있습니다.

## 프로젝트별 독립 저장소

각 저장소에는 시뮬레이션 소스, 동작 데이터, 장면별 영상 구간표, 실물 시험 기록과 실행 방법을 모았습니다. 아래 표에서 프로젝트 이름을 누르면 해당 저장소로 이동합니다.

| 구분 | 목표 | 작업 기록 | 영상 |
| --- | --- | --- | --- |
| [**LEKIWI**](https://github.com/boinlee/LEKIWI) | 단일 팔로 박스를 트레이에 담고 이동·정렬 후 랙에 적재 | [코드](https://github.com/boinlee/LEKIWI/tree/main/simulation) · [실험 결과](https://github.com/boinlee/LEKIWI/tree/main/results) · [이력](https://github.com/boinlee/LEKIWI/blob/main/TIMELINE.md) | [52.5초 시뮬레이션](https://drive.google.com/file/d/1kcQWf-_HEkCNpVWINOlIS3XsZzBLTjvk/view) |
| [**XLEROBOT**](https://github.com/boinlee/XLEROBOT) | 양팔로 행주 집기·내려놓기, 얼룩 닦기, 분리수거 수행 | [코드](https://github.com/boinlee/XLEROBOT/tree/main/simulation) · [실험 결과](https://github.com/boinlee/XLEROBOT/tree/main/results) · [이력](https://github.com/boinlee/XLEROBOT/blob/main/TIMELINE.md) | [89초 시뮬레이션](https://drive.google.com/file/d/1WkwRq0QLvZG1RTKJBfCMkkJisjQOA_9_/view) |

## 전체 작업 목록

20개 작업의 상세 문서는 각 프로젝트 저장소로 연결됩니다. 양팔 SO-101 및 공통 시뮬레이션 작업은 XLEROBOT에 모았습니다. 여기서 기본 SO-101의 ‘6축’은 팔 관절 5개와 그리퍼 모터 1개를 뜻합니다.

| 번호 | 작업 | 상세 기록 |
| --- | --- | --- |
| 01 | SO-101·XLeRobot 시뮬레이션 구축 | [모델·텔레옵](https://github.com/boinlee/XLEROBOT/blob/main/docs/01-simulation-teleoperation.md) |
| 02 | 리더암 → 시뮬레이션 텔레오퍼레이션 | [양팔 브리지·매핑](https://github.com/boinlee/XLEROBOT/blob/main/docs/01-simulation-teleoperation.md) |
| 03 | 실물 연결·캘리브레이션·오류 진단 | [양팔 하드웨어](https://github.com/boinlee/XLEROBOT/blob/main/docs/02-hardware-integration.md), [LeKiwi 연결](https://github.com/boinlee/LEKIWI/blob/main/docs/01-connection-navigation.md) |
| 04 | LeKiwi·Physical Labs 연결 복구 | [연결·자율주행](https://github.com/boinlee/LEKIWI/blob/main/docs/01-connection-navigation.md) |
| 05 | XLeRobot 양팔·이동 베이스 통합 | [부팅 환경·보드 통합](https://github.com/boinlee/XLEROBOT/blob/main/docs/02-hardware-integration.md) |
| 06 | 랙 적재용 룰베이스 동작 | [랙 적재](https://github.com/boinlee/LEKIWI/blob/main/docs/02-rack-rulebase.md) |
| 07 | 저장 자세 편집·티칭 앱 | [앱 기능·시험](https://github.com/boinlee/LEKIWI/blob/main/docs/02-rack-rulebase.md) |
| 08 | ArUco 랙 인식·정밀 정렬 | [인식·거리 기준](https://github.com/boinlee/LEKIWI/blob/main/docs/02-rack-rulebase.md) |
| 09 | 단일 팔 ACT·SmolVLA·YOLO 결합 | [단일 팔 학습](https://github.com/boinlee/LEKIWI/blob/main/docs/03-learning-vision.md) |
| 10 | 카페 정리 데이터 수집·ACT 학습 | [양팔 학습](https://github.com/boinlee/XLEROBOT/blob/main/docs/03-act-control-center.md) |
| 11 | 웹·모바일 제어센터와 ACT 연동 | [제어센터](https://github.com/boinlee/XLEROBOT/blob/main/docs/03-act-control-center.md) |
| 12 | 양팔 4개 작업 실물 시험 | [실물 시험 결과](https://github.com/boinlee/XLEROBOT/blob/main/docs/04-validation-demo.md) |
| 13 | 자율주행·팔 작업 통합 시연 | [통합 시연](https://github.com/boinlee/XLEROBOT/blob/main/docs/04-validation-demo.md) |
| 14 | Isaac Sim 애니메이션·영상 | [LEKIWI](https://github.com/boinlee/LEKIWI/blob/main/docs/04-simulation.md), [XLEROBOT](https://github.com/boinlee/XLEROBOT/blob/main/docs/01-simulation-teleoperation.md) |
| 15 | 계절 변환 LoRA·2.5D 표현 실험 | [관련 작업](docs/related-work.md) |
| 16 | Point-to-Tidy 손짓·음성 비전 앱 | [비전 연동](https://github.com/boinlee/LEKIWI/blob/main/docs/03-learning-vision.md) |
| 17 | AI 온캠퍼스 YOLO 검출 실험 | [관련 작업](docs/related-work.md) |
| 18 | 물류 자동화 교육·발표·보고 자료 | [교육](https://github.com/boinlee/LEKIWI/blob/main/docs/01-connection-navigation.md), [발표·보고](docs/related-work.md) |
| 19 | Windows·Ubuntu 모델·환경 이관 | [이관 기록](https://github.com/boinlee/XLEROBOT/blob/main/docs/05-portability-updates.md) |
| 20 | Ubuntu ACT 업데이트·환경 관리 | [최신 적용](https://github.com/boinlee/XLEROBOT/blob/main/docs/05-portability-updates.md), [환경 관리](docs/related-work.md) |

## 추가 실험 기록

- LEKIWI의 [12월 원암 적재와 중앙 마커 정렬](https://github.com/boinlee/LEKIWI/blob/main/docs/05-field-tests.md) · [박스 추적과 좌표 입력 비교](https://github.com/boinlee/LEKIWI/blob/main/docs/experiments.md)
- XLEROBOT의 [분리수거 모델 세 가지 비교](https://github.com/boinlee/XLEROBOT/blob/main/docs/06-models.md) · [양팔 실험과 오류 복구](https://github.com/boinlee/XLEROBOT/blob/main/docs/experiments.md)

## 코드·자료 찾아보기

- [프로젝트별 코드·모델·영상 링크](LINKS.md)
- [날짜별 진행 기록](TIMELINE.md)
- [근거와 검증 범위](docs/evidence.md)

이 저장소는 작업 기록과 자료 링크를 관리합니다. 공개된 개인 코드, 참고한 외부 원본, 로컬 수정본의 공개 여부를 구분했습니다. 전체 개발 폴더나 계정 정보·보정 원본·대화 원문은 업로드하지 않았습니다.

실물 시험, 저장 영상 기반 추론, 관절 로그 참고 재생, 시간 기반 애니메이션은 검증 범위가 다릅니다. 각 문서에 완료한 항목과 남은 검증을 표시했습니다. 링크 대상 자료는 각각의 원저작권과 이용 조건을 따릅니다.
