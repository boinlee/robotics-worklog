# 단일 팔 학습과 물체 선택

[전체 목록](../README.md) · [LEKIWI 안내](README.md) · [영상과 코드](../LINKS.md) · [원본 저장소](https://github.com/boinlee/LEKIWI)

전면·손목 영상과 상태 9개를 쓰는 RGB 실험, 팔 상태 6개에 물체 특징 10개를 더하는 좌표 실험을 비교합니다. 손짓·음성 기반 물체 선택은 Point-to-Tidy에서 확인할 수 있습니다.

## 관련 코드

- [RGB ACT](https://github.com/boinlee/LEKIWI/blob/main/training/train_rgb_act.py) · training/train_rgb_act.py
- [좌표 ACT](https://github.com/boinlee/LEKIWI/blob/main/training/bbox/train_act.py) · training/bbox/train_act.py
- [SmolVLA 비교](https://github.com/boinlee/LEKIWI/blob/main/training/native_act/run_pipeline.sh) · training/native_act/run_pipeline.sh
- [공간 특징](https://github.com/boinlee/LEKIWI/blob/main/training/spatial/train.py) · training/spatial/train.py
- [YOLO-ACT](https://github.com/boinlee/LEKIWI/tree/main/training/yolo_act) · training/yolo_act

[상세 기록 열기](https://github.com/boinlee/LEKIWI/blob/main/docs/03-learning-vision.md) · [시뮬레이션 영상 구간표](README.md#영상-구간표)

[Point-to-Tidy 앱과 촬영 영상](../LINKS.md#point-to-tidy)
