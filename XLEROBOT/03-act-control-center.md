# 데이터 수집·ACT 학습·제어센터

[XLEROBOT 목록](README.md)

## 학습 작업

| 작업 | 역할 |
| --- | --- |
| cloth_picking | 행주 집기 |
| cloth_placing | 행주 내려놓기 |
| stain_wiping | 얼룩 닦기 |
| table_clearing | 쓰레기·컵·접시 정리 |

- 리더암 양팔 텔레옵과 카메라를 이용한 에피소드 수집 환경 정비.
- 작업명·녹화 시간·주기·카메라 UI 문제 점검.
- 작업별 ACT 체크포인트와 저장된 전처리·정규화 연결.
- 작업대 정리 모델에서 40에피소드·20,000스텝 학습 기록 확인.
- mask_only, instance_slots, target_conditioned 추가 모델 비교.

## 제어센터

- Pi의 모바일 제어 화면과 노트북 ACT 작업 서비스 연동.
- 작업별 실기 준비·실시간 미리보기·시작 승인·중지 구현.
- 기존 주행/수동 제어와 팔 실행기의 제어권 인계·복구.
- 정상 종료 또는 오류 이후 실제 토크 해제 확인 경로 보완.
- 12월 17일 행주 내려놓기를 기존 오른팔 ACT 체크포인트로 연결.
- AP 5GHz·카메라 전송 최대 12fps 등 통신 조정.
- 트레이와 대상 검출, 쓰레기→컵→접시 선택·운반·놓기 보조 로직 실험.

분리수거 순서 보조 로직은 12월 17일 저녁 저장 영상에서 상태 전이를 확인했습니다. 그보다 앞선 실기 로그를 새 보조 로직의 실물 성공 근거로 사용하지 않습니다. 12월 21일 기본 경로는 새 배포 실행기로 전환됐습니다.

## 코드·모델·영상

- [학습 프레임워크 외부 원본](https://github.com/huggingface/lerobot)
- [로봇 외부 원본](https://github.com/Vector-Wangel/XLeRobot)
- [작업대 ACT 모델·추론 이관 폴더 — 접근 권한 필요](https://drive.google.com/drive/folders/1xgR2CgrpcsZzCLfDr-C5baHeK8lDCu2t)
- [Windows 이관 코드·학습 자료 — 접근 권한 필요](https://drive.google.com/drive/folders/1CqcDDheeBGJzoi_p_sIAt6BLD-Y3oEmO)
- [작업별 애니메이션·실기 로그 관절 참고 영상](https://drive.google.com/file/d/1xHW5EbShCA7xhlTg9hFpQZj38LytEG7b/view)

두 이관 폴더는 2026-12-21 메타데이터 확인 시 비공개였습니다. 기존 권한을 변경하지 않았습니다. 제어센터 최신 로컬 수정본의 공개 GitHub 주소는 미확인입니다.
