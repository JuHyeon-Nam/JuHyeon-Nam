<p align="center">
  <picture>
    <source media="(max-width: 934px)" srcset="https://raw.githubusercontent.com/JuHyeon-Nam/JuHyeon-Nam/main/assets/showcase/compact.png?v=2">
    <img src="https://raw.githubusercontent.com/JuHyeon-Nam/JuHyeon-Nam/main/assets/showcase/header.png?v=2" width="754" alt="남주현 · 로봇 제어와 제조 AI. 자동화 설비를 직접 다룬 경험을 살려 로봇 제어와 설비 진단 소프트웨어를 만듭니다.">
  </picture><br>
  <a href="https://github.com/JuHyeon-Nam/ur30-vision-motion"><img src="https://raw.githubusercontent.com/JuHyeon-Nam/JuHyeon-Nam/main/assets/showcase/ur30.png?v=2" width="374" alt="UR30 협동로봇 제어 · 한국생산기술연구원. 청진기를 뗄 때 로봇팔이 흔들렸습니다. 관절별 오차를 비교해 복귀 경로를 바꿨습니다."></a>
  <a href="https://github.com/JuHyeon-Nam/ksmte-2026-fall-tool-wear"><img src="https://raw.githubusercontent.com/JuHyeon-Nam/JuHyeon-Nam/main/assets/showcase/wear.png?v=2" width="374" alt="드릴 소리로 공구 마모 진단 · 한국생산제조학회 · 제1저자 발표. 가공 소리로 마모 단계를 분류하는 모델을 공동 개발해 159건 중 154건을 맞혔습니다."></a>
  <a href="https://github.com/JuHyeon-Nam/Recycle_VQA_Challenge"><img src="https://raw.githubusercontent.com/JuHyeon-Nam/JuHyeon-Nam/main/assets/showcase/vqa.png?v=2" width="374" alt="재활용품 사진 질의응답 · SSAFY AI 챌린지 · 최우수상. InternVL과 Qwen이 자주 틀리는 질문을 유형별로 나눠 재검토할 문항을 골랐습니다. 193팀 중 1위."></a>
  <a href="https://github.com/JuHyeon-Nam/ServiceRobot_AI"><img src="https://raw.githubusercontent.com/JuHyeon-Nam/JuHyeon-Nam/main/assets/showcase/phm.png?v=2" width="374" alt="무인운반로봇 고장 진단 · LightGBM · FastAPI. 로봇을 선택하면 3D 화면에서 위치를 찾고 진단 결과와 센서값을 함께 볼 수 있습니다."></a>
  <a href="https://github.com/JuHyeon-Nam/HEOGAON"><picture><source media="(max-width: 767px)" srcset="https://raw.githubusercontent.com/JuHyeon-Nam/JuHyeon-Nam/275ba45fc5ae8379f439034ebd1f8c789b9ecc1e/assets/showcase/heogaon-mobile.png"><img src="https://raw.githubusercontent.com/JuHyeon-Nam/JuHyeon-Nam/275ba45fc5ae8379f439034ebd1f8c789b9ecc1e/assets/showcase/heogaon.png" width="374" alt="허가온 · 창업 인허가 안내 · SSAFY × 카카오테크 해커톤 · 본선. AI가 업종에 맞는 질문을 하는지, 필요한 서류를 정확히 안내하는지 검증했습니다."></picture></a>
  <a href="https://github.com/whtjddlr/carch"><picture><source media="(max-width: 767px)" srcset="https://raw.githubusercontent.com/JuHyeon-Nam/JuHyeon-Nam/c6cc83e1a003568559a2e5f68b9f825f477c43cd/assets/showcase/carch-mobile.png"><img src="https://raw.githubusercontent.com/JuHyeon-Nam/JuHyeon-Nam/c6cc83e1a003568559a2e5f68b9f825f477c43cd/assets/showcase/carch.png" width="374" alt="카치 · 카드 혜택 비교 · SSAFY 프로젝트 우수상. 이번 달에 다른 카드를 썼다면 얼마나 아꼈을지 비교할 수 있는 화면을 개발했습니다."></picture></a>
  <a href="https://github.com/JuHyeon-Nam/semiconductor-process-fault-detection"><img src="https://raw.githubusercontent.com/JuHyeon-Nam/JuHyeon-Nam/main/assets/showcase/secom.png?v=2" width="374" alt="반도체 공정 불량 탐지 · SECOM · scikit-learn. 경보 기준을 바꿔 가며 놓치는 불량과 오경보가 얼마나 달라지는지 비교했습니다."></a>
  <a href="https://github.com/JuHyeon-Nam/wafer-ai-analyst"><img src="https://raw.githubusercontent.com/JuHyeon-Nam/JuHyeon-Nam/main/assets/showcase/wafer.png?v=2" width="374" alt="웨이퍼 측정 데이터 분석 · Python · Streamlit. 측정 장비가 저장한 CSV와 엑셀 파일을 읽어 소자별 특성과 이상 후보를 한 화면에 담았습니다."></a>
</p>

## 프로젝트별 시연과 분석 자료

<details>
<summary><strong>UR30 협동로봇 제어</strong> · 실물 시험과 복귀 경로</summary>

한국생산기술연구원에서 설비 작동음을 녹음하는 로봇팔의 경로를 설계했습니다. 팀원의 표적 검출 기능을 연결하고 카메라가 찾은 위치에 청진기 끝이 닿도록 좌표를 보정했습니다.

청진기를 떼는 순간 로봇팔이 흔들려 초당 125회 기록한 여섯 관절의 목표 각도와 실제 각도를 비교했습니다. 어깨 관절의 오차가 가장 컸습니다. 3 mm 후퇴한 뒤 멈추던 구간을 없애자 **이후 다섯 차례 시험에서 모두 처음 자세로 돌아왔습니다.** 시작 자세와 속도가 달라 오차는 시험별로 기록했습니다.

[저장소](https://github.com/JuHyeon-Nam/ur30-vision-motion) · [좌표 보정](https://github.com/JuHyeon-Nam/ur30-vision-motion/blob/main/docs/engineering.md) · [시험 기록](https://github.com/JuHyeon-Nam/ur30-vision-motion/blob/main/docs/trace-analysis.md) · [분석 코드](https://github.com/JuHyeon-Nam/ur30-vision-motion/blob/main/motion/trace.py)

| 3D 경로 미리보기 | UR30 실물 시험 |
| :---: | :---: |
| <a href="https://github.com/JuHyeon-Nam/ur30-vision-motion/blob/main/docs/engineering.md"><img src="https://raw.githubusercontent.com/JuHyeon-Nam/ur30-vision-motion/main/docs/images/preview.gif" alt="회색으로 표시한 현재 자세와 민트색으로 표시한 목표 자세" width="320"></a> | <a href="https://github.com/JuHyeon-Nam/ur30-vision-motion"><img src="https://raw.githubusercontent.com/JuHyeon-Nam/ur30-vision-motion/main/docs/images/approach.gif" alt="설비의 표적을 향해 이동하는 UR30 팔의 실물 시험 영상" width="320"></a> |

<sub>실물 영상은 4배속입니다. 두 영상은 재생 시점이 다릅니다.</sub>

</details>

<details>
<summary><strong>드릴 소리로 공구 마모 진단</strong> · 학회 포스터와 분류 결과</summary>

공구 사진은 구멍을 28개 뚫을 때마다 찍었지만 가공 소리는 매번 녹음했습니다. 두 번의 촬영 사이에도 공구 상태를 추정하려고 두 마이크의 신호로 마모 단계를 분류하는 모델을 공동 개발했습니다. 한국생산제조학회 2026년 추계학술대회에서 제1저자로 발표했습니다.

같은 공구 두 개로 얻은 기록 중에서 마모 단계를 확인할 수 있는 159건을 평가했습니다. 가공 소리만 썼을 때 정확도는 94.3%였고 직전 예측을 반영하니 96.9%로 올랐습니다. **심한 마모 39건 중 놓친 건수는 두 방식 모두 4건이었습니다.**

[저장소](https://github.com/JuHyeon-Nam/ksmte-2026-fall-tool-wear) · [학회 포스터](https://github.com/JuHyeon-Nam/ksmte-2026-fall-tool-wear/blob/master/docs/poster.pdf) · [실험 방법과 평가 범위](https://github.com/JuHyeon-Nam/ksmte-2026-fall-tool-wear/blob/master/docs/research-summary.md)

<a href="https://github.com/JuHyeon-Nam/ksmte-2026-fall-tool-wear/blob/master/docs/research-summary.md"><img src="https://raw.githubusercontent.com/JuHyeon-Nam/ksmte-2026-fall-tool-wear/master/assets/errors-by-stage.png" alt="초기 마모 오분류 2건에서 1건, 중간 마모 3건에서 0건, 심한 마모 4건으로 동일" width="550"></a>

</details>

<details>
<summary><strong>재활용품 사진 질의응답</strong> · 193개 팀 중 1위</summary>

사진을 보고 네 가지 보기 중 하나를 고르는 SSAFY AI 챌린지에서 InternVL 실험을 맡았습니다. 틀린 답에도 높은 점수를 주는 경우가 있어 팀원들과 같은 사진과 질문에 두 모델이 어떻게 답했는지 비교했습니다.

물건의 개수와 위치는 InternVL이, 재질과 분리배출 방법은 Qwen이 더 잘 맞혔습니다. 오답이 잦은 질문 유형과 상위 두 보기의 점수 차를 바탕으로 재검토할 문항을 골랐습니다. **최종 점수 0.97635로 최우수상**을 받았습니다.

[저장소](https://github.com/JuHyeon-Nam/Recycle_VQA_Challenge)

| 최우수상 시상식 | 최종 순위표 |
| :---: | :---: |
| <a href="https://raw.githubusercontent.com/JuHyeon-Nam/Recycle_VQA_Challenge/master/assets/award_ceremony.jpg"><img src="https://raw.githubusercontent.com/JuHyeon-Nam/Recycle_VQA_Challenge/master/assets/award_ceremony.jpg" alt="최우수상 시상식" width="275"></a> | <a href="https://raw.githubusercontent.com/JuHyeon-Nam/Recycle_VQA_Challenge/master/assets/leaderboard_private.png"><img src="https://raw.githubusercontent.com/JuHyeon-Nam/Recycle_VQA_Challenge/master/assets/leaderboard_private.png" alt="최종 순위표" width="275"></a> |

</details>

<details>
<summary><strong>무인운반로봇 고장 진단</strong> · 3D 관제 화면</summary>

가상 공장에서 운행하는 무인운반로봇 27대의 상태를 한 화면에 모았습니다. 목록에서 로봇을 고르면 3D 화면이 해당 로봇을 따라갑니다. 오른쪽에서 진단 결과와 배터리 잔량, 진동, 온도 변화를 확인하고 정비를 요청할 수 있습니다.

LightGBM으로 정상 상태와 여덟 가지 고장을 구분했습니다. 모델이 특정 장소를 고장과 연결해 학습하지 않도록 위치 좌표는 입력에서 뺐습니다. 아래 화면은 합성 데이터와 기존 기록으로 **AGV-03의 주행 경로에 장애물이 있는 상황**을 재현한 예입니다.

[저장소](https://github.com/JuHyeon-Nam/ServiceRobot_AI) · [기존 화면 시연 · 38초](https://github.com/JuHyeon-Nam/ServiceRobot_AI/blob/main/assets/twin_walkthrough.mp4) · [모델 평가](https://github.com/JuHyeon-Nam/ServiceRobot_AI/blob/main/docs/MODEL_CARD.md)

<a href="https://raw.githubusercontent.com/JuHyeon-Nam/JuHyeon-Nam/main/assets/showcase/robot-diagnosis.png"><img src="https://raw.githubusercontent.com/JuHyeon-Nam/JuHyeon-Nam/main/assets/showcase/robot-diagnosis.png" alt="가상 공장 AGV-03 위치와 경로 장애물 진단, 센서 추이" width="800"></a>

<sub>12월 15일 개편 화면입니다. 공개 저장소와 영상은 개편 전 버전입니다.</sub>

| 개편 전 관제 화면 | 고장 진단에 쓰인 센서 특징 |
| :---: | :---: |
| <a href="https://raw.githubusercontent.com/JuHyeon-Nam/ServiceRobot_AI/main/assets/twin_workspace.png"><img src="https://raw.githubusercontent.com/JuHyeon-Nam/ServiceRobot_AI/main/assets/twin_workspace.png" alt="개편 전 관제 화면" width="275"></a> | <a href="https://raw.githubusercontent.com/JuHyeon-Nam/ServiceRobot_AI/main/assets/feature_importance.png"><img src="https://raw.githubusercontent.com/JuHyeon-Nam/ServiceRobot_AI/main/assets/feature_importance.png" alt="고장 진단에 쓰인 센서 특징" width="275"></a> |

</details>

<details>
<summary><strong>허가온 · 창업 인허가 안내</strong> · AI 응답 검증</summary>

판매 품목을 말하지 않은 신청자에게 AI가 어떤 상품을 팔지 먼저 묻는지 확인했습니다. 안내한 서류와 담당 부서가 법령이나 정부 문서에 근거하는지도 검토했습니다.

SSAFY와 카카오테크가 함께한 AI 해커톤에서 **103개 팀 중 본선 6개 팀에 선정됐습니다.**

[저장소](https://github.com/JuHyeon-Nam/HEOGAON) · [시연 영상](https://youtu.be/qiv1yjfYUZQ)

<p align="center">
  <a href="https://raw.githubusercontent.com/JuHyeon-Nam/JuHyeon-Nam/main/heogaon-diagnosis-app.png"><img src="https://raw.githubusercontent.com/JuHyeon-Nam/JuHyeon-Nam/main/heogaon-diagnosis-app.png" alt="창업 인허가 진단" width="284"></a>&#8194;
  <a href="https://raw.githubusercontent.com/JuHyeon-Nam/JuHyeon-Nam/main/heogaon-documents-app.png"><img src="https://raw.githubusercontent.com/JuHyeon-Nam/JuHyeon-Nam/main/heogaon-documents-app.png" alt="준비 서류 안내" width="284"></a>
</p>

</details>

<details>
<summary><strong>카치 · 카드 혜택 비교</strong> · 월별 소비 분석</summary>

이번 달에 쓴 금액을 다른 카드로 결제했다면 혜택이 얼마나 달라졌을지 비교하는 서비스입니다. Vue로 카드 메인과 소비계획·분석 화면을 개발하고 팀원이 만든 API를 연결했습니다.

월별 지출을 업종별로 나눠 보여 주고 같은 소비 내역으로 보유 카드와 추천 카드의 예상 혜택을 비교할 수 있게 했습니다.

[저장소](https://github.com/whtjddlr/carch)

<p align="center">
  <a href="https://raw.githubusercontent.com/whtjddlr/carch/81356ac769b7a8ca839a48dcae94e54acb829b40/docs/screenshots/appstore/iphone-6-9/01_cards_home.png"><img src="https://raw.githubusercontent.com/whtjddlr/carch/81356ac769b7a8ca839a48dcae94e54acb829b40/docs/screenshots/appstore/iphone-6-9/01_cards_home.png" alt="보유 카드" width="284"></a>&#8194;
  <a href="https://raw.githubusercontent.com/whtjddlr/carch/81356ac769b7a8ca839a48dcae94e54acb829b40/docs/screenshots/appstore/iphone-6-9/02_analytics.png"><img src="https://raw.githubusercontent.com/whtjddlr/carch/81356ac769b7a8ca839a48dcae94e54acb829b40/docs/screenshots/appstore/iphone-6-9/02_analytics.png" alt="월별 소비 분석" width="284"></a>
</p>

</details>

<details>
<summary><strong>반도체 공정 불량 탐지</strong> · 탐지율과 오경보</summary>

SECOM 공정 데이터로 경보 기준에 따라 불량을 얼마나 더 찾고 정상 제품을 몇 건이나 다시 검사해야 하는지 비교했습니다.

선택한 기준으로 불량 21건 중 16건을 찾아냈습니다. 정상 293건 중 66건에도 경보가 울렸습니다. **놓친 불량을 줄일 때 추가 검사 물량이 얼마나 늘어나는지** 기준별로 정리했습니다.

[저장소](https://github.com/JuHyeon-Nam/semiconductor-process-fault-detection) · [평가 조건과 결과](https://github.com/JuHyeon-Nam/semiconductor-process-fault-detection/blob/main/reports/model_card.md)

| 경보 기준에 따른 성능 | 불량 탐지와 오경보 건수 |
| :---: | :---: |
| <a href="https://raw.githubusercontent.com/JuHyeon-Nam/semiconductor-process-fault-detection/main/reports/figures/threshold_tradeoff.png"><img src="https://raw.githubusercontent.com/JuHyeon-Nam/semiconductor-process-fault-detection/main/reports/figures/threshold_tradeoff.png" alt="경보 기준에 따른 성능" width="275"></a> | <a href="https://raw.githubusercontent.com/JuHyeon-Nam/semiconductor-process-fault-detection/main/reports/figures/confusion_matrix_best.png"><img src="https://raw.githubusercontent.com/JuHyeon-Nam/semiconductor-process-fault-detection/main/reports/figures/confusion_matrix_best.png" alt="불량 탐지와 오경보 건수" width="275"></a> |

</details>

<details>
<summary><strong>웨이퍼 측정 데이터 분석</strong> · 측정 곡선과 이상 후보</summary>

한 파일에 섞여 있던 측정 조건과 전기 신호를 구분해 읽고 다이오드와 저항 등 소자별 특성을 추출했습니다. Streamlit 화면에서 이상 후보를 고른 뒤 측정 곡선을 확인할 수 있게 했습니다.

확정된 불량 기록이 적어 분류 모델은 실제 측정값의 분포를 바탕으로 만든 가상 불량 사례로 평가했습니다.

[저장소](https://github.com/JuHyeon-Nam/wafer-ai-analyst)

| 측정 결과 요약 | 소자별 측정 특징 |
| :---: | :---: |
| <a href="https://raw.githubusercontent.com/JuHyeon-Nam/wafer-ai-analyst/main/docs/assets/dashboard_summary.png"><img src="https://raw.githubusercontent.com/JuHyeon-Nam/wafer-ai-analyst/main/docs/assets/dashboard_summary.png" alt="측정 결과 요약" width="275"></a> | <a href="https://raw.githubusercontent.com/JuHyeon-Nam/wafer-ai-analyst/main/docs/assets/feature_table_preview.png"><img src="https://raw.githubusercontent.com/JuHyeon-Nam/wafer-ai-analyst/main/docs/assets/feature_table_preview.png" alt="소자별 측정 특징" width="275"></a> |

</details>

## 경력과 교육

**한국생산기술연구원** · 협동로봇 제어와 제조 AI 현장실습 (2026)<br>
**자동화 설비 시운전·점검** · PLC 입출력과 센서 신호를 장비 동작과 대조 (2023–2025, 두 차례 근무)<br>
**정밀 커넥터 생산·검사** · 현미경 검사 및 도면 공차 확인 (2020–2021)

소프트웨어융합공학 전공 · 2027년 2월 졸업 예정 · SSAFY 15기<br>
정밀기계 전공(고교) · 반도체시스템 전공 과목 이수 · 경영학사 취득
