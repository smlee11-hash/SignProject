# 실행 · 학습 · 평가 안내

## 환경

원래 환경의 패키지 기록은 [environment_original.txt](environment_original.txt)입니다. TensorFlow 2.10.0/Keras 2.10.0, MediaPipe 0.10.11, NumPy 1.23.5 등의 버전이 기록돼 있습니다.

이 파일은 당시 환경의 보관 기록이며 검증된 설치 잠금 파일이 아닙니다. TensorFlow/MediaPipe의 protobuf 요구사항, 일부 패키지의 Python·NumPy 요구 버전, OpenCV 패키지 중복을 확인하고 환경을 구성해야 합니다. 그대로 `pip install -r`하면 깨끗한 환경에서 의존성 충돌이 발생할 수 있으므로 검증된 설치 절차로 제시하지 않습니다.

필요한 직접 의존성: `tensorflow`, `numpy`, `opencv-python` 또는 호환 OpenCV 패키지, `mediapipe`, `pyserial`, `Pillow`, `scikit-learn`, `matplotlib`. 새 PC 환경 설치·장치 실행 검증은 완료하지 않았습니다.

## 장갑 인식

저장소 루트에서 실행합니다. 카메라 기본 장치 번호는 0, 포트 기본값은 COM9입니다.

```powershell
python python/run_with_arduino.py --skip-upload --port COM9
```

직접 실행 시:

```powershell
$env:NSU_SERIAL_PORT = 'COM9'
python python/run.py
```

펌웨어 업로드를 함께 하려면 Arduino CLI와 `arduino:avr:mega` 보드 지원이 별도로 필요합니다. 연결 상태를 확인한 뒤 `--skip-upload`를 제외합니다. 이 저장소 정리 중 펌웨어 업로드는 수행하지 않았습니다.

```powershell
python python/run_with_arduino.py --port COM9 --board-fqbn arduino:avr:mega
```

모델 경로를 바꾸려면 `NSU_RUN_MODEL_DIR` 또는 `NSU_VISION_MODEL_DIR`를 지정합니다. 모델만 교체하지 말고 대응 스케일러·라벨·설정도 함께 유지합니다.

## 학습

원본 참여자 데이터는 저장소에서 제외했습니다. 데이터 없이 아래 학습 명령만으로 논문 결과를 재현할 수는 없습니다. 수집 시 `python/collect.py`가 사용하는 구조와 세션 메타데이터를 유지해야 합니다.

최종 FRF 설정:

```powershell
$env:NSU_DATA_PATH = 'dataset_fusion_hold_v4_flags'
$env:NSU_OUTPUT_DIR = 'outputs/frf_seed45'
$env:NSU_RANDOM_SEED = '45'
$env:NSU_SENSOR_MODE = 'imu_flags'
$env:NSU_USE_FLEX_POSTURE = '1'
$env:NSU_USE_IMU_SUMMARY = '0'
$env:NSU_MODEL_VARIANT = 'input_only'
python python/train.py
```

Vision 비교 모델:

```powershell
$env:NSU_VISION_DATA_DIR = 'dataset_fusion_hold_v4_flags'
$env:NSU_VISION_RESULT_DIR = 'outputs/vision_seed43'
$env:NSU_RANDOM_SEED = '43'
python python/vision_train.py
```

`python/vision_train.py`는 원본 최종 5-seed 비교 스크립트가 호출하던 루트 버전을 선별했습니다. 별도 맨손 데이터용 업로드 묶음의 학습 버전과 혼동하지 않습니다. 실행 `python/vision_run.py`는 상대 모델 경로가 정리된 묶음 버전입니다.

## 저장 데이터 평가

평가 데이터의 `manifest.json`과 각 sample 파일이 필요합니다. manifest에는 `gt_label`, `target_npy`/`copied_npy`/`source_npy` 중 유효한 경로, 대응 JSON 경로가 있어야 합니다. 새 위치에서는 경로를 함께 맞춥니다.

```powershell
python python/evaluate.py --model-dir models/final_run/feature_redesigned_seed45 --dataset-dir live_eval_dataset/all
```

이 명령은 지정된 단일 모델에 대한 평가이며 README의 5-seed 평균 전체를 재생성하는 명령이 아닙니다. 원본 평가 데이터와 5개 시드의 전체 모델을 배포하지 않았으므로 이 저장소만으로 표의 완전 재현은 불가능합니다. 결과 파일은 모델 폴더에 생성되며 Git에서 제외합니다.

## 단일 시연 모델과 성능표

| 시연 모델 | 선정 기록 | 단일 모델 Accuracy / Macro F1 |
|---|---|---|
| FRF seed45 | 기존 5개 시드 중 높은 Practical 평균 | 87.36% / 86.48% |
| Vision seed43 | 기존 5개 시드 중 낮은 Practical 평균 | 67.50% / 63.17% |

이 비대칭 선택은 기존 시연 자료의 구성입니다. 두 단일 모델 간 차이를 객관적인 개선 수치로 사용하지 않습니다. README에는 검증된 5-seed 평균인 70.36%→85.03%를 사용합니다.
