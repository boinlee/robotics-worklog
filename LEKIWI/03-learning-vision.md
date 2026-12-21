# 단일 팔 모방학습·비전·Point-to-Tidy

[LEKIWI 목록](README.md)

## ACT·SmolVLA와 시각 정보 결합

- 박스 집기·놓기, 트레이 들기 데이터와 모델 정리.
- 기존 ACT, 재학습 ACT best, SmolVLA best 및 정규화·전처리 파일 패키징.
- YOLO 검출, 박스 좌표, 공간 정보, 대상 조건과 정책을 결합하는 실험.
- 기록된 테스트 에피소드의 예측 오차 확인. 실물·시뮬레이션 폐루프 작업 성공률은 별도 미검증.

단일 팔 모델은 상태·행동이 6차원이며 원래 베이스까지 포함하는 LeKiwi 인터페이스와 다릅니다. 팔 어댑터와 바퀴 정지 처리, 수집 당시 카메라·관절 순서·보정 일치가 필요합니다. 가중치만 모터에 직접 보내는 구성이 아닙니다.

코드 참고: [YOLO-ACT 외부 원본](https://github.com/roboseasy/YOLO-ACT), [LeRobot 외부 원본](https://github.com/huggingface/lerobot). 이 PC의 추가 실험 패치와 단일 팔 모델 묶음의 공개 다운로드 URL은 미확인입니다.

## Point-to-Tidy

박스를 가리키고 말하면 대상 박스·트레이를 선택하고 윤곽과 정리 상태를 표시하는 비전 앱입니다.

- 손짓·음성 트리거, 대상 고정, 윤곽 강조와 트레이 내부 개수 표시.
- 웹캠 실시간 지시와 녹화 영상의 로봇 정리 인식 시험.
- 원본 박스 데이터 100에피소드 중 20개에서 200장 추출.
- 학습 15에피소드·150장 / 검증 5에피소드·50장으로 에피소드 분리.
- YOLO11n을 box/pallet 2개 클래스로 100에포크 전이학습.
- 지시·동작 선택·순서 변경·계획 확정·JSON 내보내기 기능.

공개 README의 시연은 지시→앱→로봇 촬영본을 연결해 보여 줍니다. 최신 코드 설명상 작업계획 저장 API가 실제 로봇 명령을 직접 보내지는 않으며 실행부 연동이 별도로 필요합니다.

## 코드·영상

- [boinlee/point-to-tidy — 개인 프로젝트 소스](https://github.com/boinlee/point-to-tidy)
- [실제 학습·검증 코드](https://github.com/boinlee/point-to-tidy/tree/main/training)
- [현재 구현 범위와 카메라 파이프라인](https://github.com/boinlee/point-to-tidy/blob/main/CAMERA_STUDIO.md)
- [공개 시연 MP4](https://github.com/boinlee/point-to-tidy/blob/main/demo/demo_instruction_app_robot.mp4)
- [공개 결과 데모 폴더](https://github.com/boinlee/point-to-tidy/tree/main/submission)
