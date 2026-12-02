# EEG Motor Imagery Classification

## 1. 프로젝트 개요

운동 상상 EEG 신호를 이용하여 왼손과 오른손의 운동 의도를 분류하는 프로젝트이다. 세 가지 분류 알고리즘의 성능을 비교하고, 분류 결과를 가상환경의 이동 명령으로 변환하였다.

## 2. 사용 데이터

- PhysioNet EEG Motor Movement/Imagery Dataset
- 피험자: 10명
- 전체 샘플: 450개
- 샘플링 주파수: 160 Hz
- EEG 채널: 64개
- 데이터 출처: https://physionet.org/content/eegmmidb/1.0.0/

## 3. 비교 알고리즘

- K-Nearest Neighbors (KNN)
- Decision Tree
- Linear Support Vector Machine (SVM)

## 4. 실험 방법

- 8~30 Hz 대역 통과 필터 적용
- Mu 및 Beta 주파수 대역 특징 추출
- 전체 64채널과 운동 관련 9채널 비교
- 피험자 단위 5-Fold 교차 검증
- 정확도, Macro F1 Score, 학습 시간, 예측 시간 측정

## 5. 실험 결과

| Algorithm | 64 Channels | 9 Channels |
|---|---:|---:|
| KNN | 49.33% | 47.78% |
| Decision Tree | 53.56% | 48.67% |
| Linear SVM | 51.33% | 54.44% |

9채널을 사용한 Linear SVM이 이번 실험에서 가장 높은 정확도를 기록하였다. 다만 전체적인 정확도가 낮아 실제 BMI 제어에 적용하기 위해서는 추가적인 개선이 필요하다.

## 6. 실행 방법

1. Google Colab에 접속한다.
2. EEG_Classification.ipynb 파일을 업로드한다.
3. 런타임 메뉴에서 모두 실행을 선택한다.
4. EEG 데이터는 실행 과정에서 자동으로 다운로드된다.
5. 실험 결과 CSV, 그래프 및 시뮬레이션을 확인한다.

## 7. 사용 라이브러리

- MNE
- NumPy
- SciPy
- Pandas
- Scikit-learn
- Matplotlib
- Pillow

## 8. 결과 파일

- EEG_Classification.ipynb: 전체 소스 코드
- experiment_results.csv: 기본 실험 결과
- experiment_summary.csv: 기본 실험 요약
- selected_experiment_results.csv: 9채널 실험 결과
- selected_experiment_summary.csv: 9채널 실험 요약
- channel_comparison.csv: 채널별 성능 비교
- figures/: 실험 결과 그래프
- eeg_control_demo.gif: 가상환경 이동 시뮬레이션

## 9. AI 활용

ChatGPT를 활용하여 실험 설계, Python 코드 작성, 오류 해결 및 실험 결과 분석에 도움을 받았다. 실험은 Google Colab에서 실행하였으며 실제 측정 결과를 사용하였다.

## 10. 프로젝트의 한계

본 프로젝트는 공개 EEG 데이터를 이용한 오프라인 분류 및 제어 시뮬레이션이며, 실시간 EEG 측정이나 실제 BMI 장치 제어를 구현한 것은 아니다.
