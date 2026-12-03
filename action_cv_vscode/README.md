# [프로젝트 2] 사람 행동 이미지 분류 — VS Code용 코드

Stanford 40 Actions 중 8개 행동(등반·점프·자전거·승마·보트 노 젓기·달리기·활쏘기·프리스비) 분류.
ResNet18로 Scratch / Feature Extraction / Fine-tuning 비교 → 오류 분석 → 개선 실험 → Test 평가 → 추가 검증.

## 1. 폴더 구조

```
action_cv_vscode/
├─ README.md
├─ requirements.txt
├─ action_common.py          # 공통 함수: 전처리(Resize+Padding), Dataset, 모델 생성, 학습, 평가, Grad-CAM
├─ 01_eda_baseline.py        # STEP 1~3: 데이터 점검·EDA, 베이스라인 3종, Val 오류 분석
├─ 02_improve_test.py        # STEP 4~5: 개선 실험 E1~E5, seed 반복, 최종 모델 선정, Test 1회 평가
├─ 03_padding_check.py       # 추가: Padding으로 손해 보는 이미지 찾기 (팀 베이스라인 항목 7 검증)
├─ 04_two_stage.py           # 추가: 2단계 학습(head 5 → tune 10) vs Fine-tuning
├─ 05_background_check.py    # 추가: 배경 의존 확인 + 재검증(개선 학습 후 같은 묶음 비교)
├─ 06_background_removal_validity.py  # 추가: 달리기·점프·프리스비만 배경 제외해도 되는가 (정답 누수 검증)
├─ 06_background_removed_3class.py  # 추가: 달리기·점프·프리스비만 배경을 가리고 학습하면?
├─ outputs/                  # 실행 결과 CSV·그림 (실제 실행값). 모델 가중치(.pt)는 용량 때문에 빠져 있음
├─ action_dataset/           # ← 직접 넣기: action_dataset.zip을 여기에 풀기
└─ weights/                  # ← 선택: 같은 사전학습 가중치로 재현할 때만
```

## 2. 준비

1. VS Code 확장: **Python**, **Jupyter** 설치
2. 터미널에서
   ```bash
   pip install -r requirements.txt
   ```
3. 데이터: `action_dataset.zip`을 이 폴더에 `action_dataset/`으로 풀기 → `action_dataset/metadata.csv`가 있어야 함
4. 사전학습 가중치 (둘 중 하나)
   - **아무것도 안 하면**: torchvision 기본 ImageNet 가중치(`ResNet18_Weights.DEFAULT`)를 자동으로 내려받습니다 (인터넷 필요). 수치가 아래 결과와 조금 다를 수 있습니다.
   - **결과를 똑같이 재현하려면**: 아래 파일을 받아 `weights/resnet18_imagenet.pth`로 저장
     `https://github.com/huggingface/pytorch-image-models/releases/download/v0.1-rsb-weights/resnet18_a1_0-d63eafa0.pth`
     (ImageNet-1k로 학습한 ResNet18, 구조는 torchvision ResNet18과 같음)

## 3. 실행 방법

**순서대로 실행**해야 합니다. 뒤 파일이 앞 파일의 `outputs/` 결과(모델 가중치 포함)를 읽습니다.

| 순서 | 파일 | 하는 일 | CPU 2코어 기준 시간 |
| --- | --- | --- | --- |
| 1 | `01_eda_baseline.py` | EDA, Scratch·FE·FT 학습, 전처리 검증, Val 오류 분석 | 약 35분 |
| 2 | `02_improve_test.py` | E1~E5, seed 반복, 최종 선정, Test 평가 | 약 2시간 |
| 3 | `03_padding_check.py` | Padding vs Center Crop 이미지별 비교 | 약 5분 |
| 4 | `04_two_stage.py` | 2단계 학습 seed 2개 | 약 20분 |
| 5 | `05_background_check.py` | 배경색 분석, 배경만 남긴 실험, 재검증 | 약 15분 |
| 6 | `06_background_removal_validity.py` | 3개 클래스만 배경 제외 vs 전체 적용 (Val Macro F1) | 약 10분 |
| 6 | `06_background_removed_3class.py` | 3개 클래스만 배경 가림 vs 전부 가림 (02의 결과 불필요) | 약 5분 |

GPU가 있으면 자동으로 GPU를 씁니다 (훨씬 빠름).

- **셀 단위 실행 (추천)**: 파일을 열면 `# %%` 위에 **Run Cell**이 보입니다. 위에서부터 차례로 누르면 오른쪽 Interactive Window에 표·그림이 나옵니다.
- **파일 전체 실행**: 터미널에서 `python 01_eda_baseline.py`
- **빠른 오류 점검 (smoke)**: 데이터 일부·Epoch 1~2로 짧게 돌려 코드 오류만 확인
  - Windows PowerShell: `$env:SMOKE="1"; python 01_eda_baseline.py` (끝나면 `Remove-Item Env:SMOKE`)
  - Mac/Linux: `SMOKE=1 python 01_eda_baseline.py`
  - smoke 결과는 `outputs/`를 덮어쓰므로, 점검 후 정식 실행을 다시 하세요.

## 4. 팀 베이스라인 (항목 7~11)

| No | 항목 | 선택 | 상태 |
| --- | --- | --- | --- |
| 7 | 이미지 크기 변환 | Resize + Padding | 미확정 (03·01의 2-5 결과로 논의 필요) |
| 8 | 입력 해상도 | 224×224 | 확정 |
| 9 | Padding 색 | ImageNet 평균값 (124, 116, 104) | 확정 |
| 10 | 정규화 | 모든 전략에 ImageNet 정규화 | 확정 |
| 11 | 초기 증강 | 증강 없이 기준선 | 확정 |

결정 근거는 `01_eda_baseline.py` 맨 위 "팀 베이스라인 결정 기록"에 있습니다.

## 5. 결과 요약 (실제 실행값)

| 단계 | 결과 |
| --- | --- |
| 베이스라인 Val Macro F1 | Scratch 0.561 / Feature Extraction 0.892 / Fine-tuning 0.887 |
| 개선 실험 (Val) | 증강 +0.018, 해상도 320 +0.025, Partial FT −0.006, 증강+320 +0.024 (기준 FT 0.887 대비) |
| 최종 모델 | FE + 해상도 320 (Val seed 평균 0.897, 학습 약 40초) |
| **Test** | **Macro F1 0.903, Accuracy 0.908** (1,231장) |
| 2단계 학습 (Val) | 평균 0.878 vs Fine-tuning 0.890 → 개선 없음 |
| 배경 의존 | 배경만 남겨도 Val F1 0.808. Test에서 잔디 ≥30% 달리기 정확도 0.471 |
| 재검증 | 미리 정한 규칙으로는 채택 없음 (Val 묶음 9장으로 판단 불가). 회색조 사본이 전체 F1을 올리는 경향 |
| 3개 클래스만 배경 가림 | Val 0.902 vs 기준 0.897 (약 1장 차이). 전부 가려도 0.902로 같음. 224에서는 0.846으로 하락 → 효과 불안정 |
| 3개 클래스만 배경 제외 (Val) | 정답으로 골라 처리하면 Test에 적용 불가. 현실 조건 0.866·0.801로 하락 / 전체에 사본 증강(V2) 0.910 |
