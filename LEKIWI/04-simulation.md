# Isaac Sim — 바닥 트레이에서 단층 랙까지

[LEKIWI 목록](README.md)

## 시나리오

1. 바닥 박스 2개를 트레이에 담기.
2. 트레이 밑 홈을 파지해 들기.
3. 제자리에서 180도 회전.
4. 랙 방향으로 주행.
5. ArUco 정렬을 재현하고 카메라 기준 24cm 앞에서 정지.
6. 베이스를 고정한 뒤 단층 랙에 적재.

최종 영상은 **52.5초·24fps·1920×1080**입니다. 2026-12-20 v4에서 실물 영상의 집게 모양을 참고해 위 손가락을 세우고 아래 고정 손가락이 하부 홈을 받치도록 수정했습니다. 파지각과 접점은 영상 기준 근사치입니다.

운반·회전·정렬 중 팔은 고정하고, 41.708초부터 베이스 정지, 42.75초부터 팔 적재를 시작하도록 구성했습니다. 맵 내부 110×167cm, 트레이 11.8×7×3.5cm, 단층 랙 상판 높이 5.05cm 기준을 반영했습니다.

## 코드·영상·실행 자료

- [최종 전체 MP4](https://drive.google.com/file/d/1kcQWf-_HEkCNpVWINOlIS3XsZzBLTjvk/view)
- [실행 코드·씬·모델 패키지](https://drive.google.com/file/d/1PREriJq9SabPg99nZ_qn19AwPmGO5p1Q/view)
- [작업별 15개·관절 참고 6개 영상 ZIP — 두 로봇 공통](https://drive.google.com/file/d/1xHW5EbShCA7xhlTg9hFpQZj38LytEG7b/view)
- [온라인 자료 인덱스](https://drive.google.com/file/d/14lJP1NP_dCB9w-iOk31Unkj9DvXR3lVS/view)

코드 ZIP 안의 `lekiwi_measured/build_experiment.py`, `lekiwi_measured/grasp_ik.py`, `scenario.py`, `arm_replays/play.py`와 `lekiwi_scene.usda`가 관련 자료입니다. 전체 압축을 풀어 참조 파일을 함께 사용합니다.

## 검증 범위

Ubuntu/Linux와 Isaac Sim 6.0.0-rc.59에서 재생·패키지 참조·팔/베이스 고정 조건을 확인했습니다. Windows 실행기는 제공되지만 해당 장비에서 검증하지 않았습니다.

이 패키지는 **시간 기반 Xform 애니메이션**입니다. 접촉 물리 파지, 실시간 ACT 추론·Nav2·ArUco 검출 또는 실제 로봇 제어를 실행하지 않습니다. 실물 녹화 JSON의 관절 참고 재생도 포함하지만 실제 영점·방향과 말단 정확도 검증은 남아 있습니다.
