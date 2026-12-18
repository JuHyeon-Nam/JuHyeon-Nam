## 남주현 · 로봇 제어와 제조 AI

자동화 설비의 시운전과 점검을 약 2년간 맡았습니다. 한국생산기술연구원에서는 협동로봇의 이동 경로를 설계하고 실제 동작을 검증했습니다. 드릴 소리로 공구 마모를 판별하는 모델도 공동 개발했습니다.

**저장소** · [UR30 제어](https://github.com/JuHyeon-Nam/ur30-vision-motion) · [공구 마모 분류](https://github.com/JuHyeon-Nam/ksmte-2026-fall-tool-wear) · [SSAFY AI 챌린지](https://github.com/JuHyeon-Nam/Recycle_VQA_Challenge)

### [UR30 협동로봇의 경로 설계와 실물 시험](https://github.com/JuHyeon-Nam/ur30-vision-motion)

설비의 작동음을 녹음하기 위해 로봇팔이 지정된 곳에 청진기를 4초간 대고 돌아오도록 했습니다. 팀원이 만든 표적 검출 기능을 연동하고 카메라가 찾은 지점에 청진기 끝이 닿도록 좌표를 보정했습니다.

| 3D 경로 미리보기 | UR30 실물 시험 |
| :---: | :---: |
| <a href="https://github.com/JuHyeon-Nam/ur30-vision-motion/blob/main/docs/engineering.md"><img src="https://raw.githubusercontent.com/JuHyeon-Nam/ur30-vision-motion/main/docs/images/preview.gif" alt="회색으로 표시한 현재 자세와 민트색으로 표시한 목표 자세" width="320"></a> | <a href="https://github.com/JuHyeon-Nam/ur30-vision-motion"><img src="https://raw.githubusercontent.com/JuHyeon-Nam/ur30-vision-motion/main/docs/images/approach.gif" alt="설비의 표적을 향해 이동하는 UR30 팔의 실물 시험 영상" width="320"></a> |

<sub>실물 영상은 4배속입니다. 두 영상은 재생 시점이 다릅니다.</sub>

청진기를 뗄 때 로봇팔이 흔들렸습니다. 여섯 관절의 각도를 초당 125회씩 기록해 목표 각도와 비교하니 어깨 관절의 오차가 가장 컸습니다. 청진기를 3 mm 뗀 뒤 잠시 멈추는 대신 한 번에 물러나도록 경로를 바꿨습니다. 이후 시험마다 시작 자세와 속도는 달랐지만 **다섯 번 모두 처음 자세로 복귀했습니다.**

[좌표 보정과 경로 계산](https://github.com/JuHyeon-Nam/ur30-vision-motion/blob/main/docs/engineering.md) · [관절별 오차와 복귀 기록](https://github.com/JuHyeon-Nam/ur30-vision-motion/blob/main/docs/trace-analysis.md) · [분석 코드](https://github.com/JuHyeon-Nam/ur30-vision-motion/blob/main/motion/trace.py)

### [드릴 소리로 공구 마모 단계 분류](https://github.com/JuHyeon-Nam/ksmte-2026-fall-tool-wear)

**한국생산제조학회 2026년 추계학술대회 · 제1저자 포스터 발표**

공구 사진은 구멍을 28개 뚫을 때마다 찍었지만 소리는 매번 녹음했습니다. 사진을 찍지 않은 구간에서도 마모 상태를 추정하려고 두 마이크의 녹음 신호를 함께 분석했습니다.

두 공구의 시험 기록 159건에서 가공 소리만으로 마모 단계를 맞힌 비율은 94.3%였습니다. 직전 예측을 함께 쓰자 **정확도는 96.9%로 올랐습니다.** 마모가 심한 39건 중 놓친 건수는 두 방식 모두 4건이었습니다.

<a href="https://github.com/JuHyeon-Nam/ksmte-2026-fall-tool-wear/blob/master/docs/research-summary.md"><img src="https://raw.githubusercontent.com/JuHyeon-Nam/ksmte-2026-fall-tool-wear/master/assets/errors-by-stage.png" alt="초기 마모 오분류 2건에서 1건, 중간 마모 3건에서 0건, 심한 마모 4건으로 동일" width="550"></a>

[학회 포스터 PDF](https://github.com/JuHyeon-Nam/ksmte-2026-fall-tool-wear/blob/master/docs/poster.pdf) · [실험 방법과 평가 기준](https://github.com/JuHyeon-Nam/ksmte-2026-fall-tool-wear/blob/master/docs/research-summary.md)

### [재활용품 사진 질의응답 모델 비교](https://github.com/JuHyeon-Nam/Recycle_VQA_Challenge)

**SSAFY AI 챌린지 최우수상 · 193개 팀 중 1위**

재활용품 사진을 보고 네 가지 보기 중 답을 고르는 대회에서 InternVL 실험을 맡았습니다. 같은 질문에 두 모델이 고른 답을 비교하니 개수와 위치는 InternVL이, 재질과 분리배출 방법은 Qwen이 더 잘 맞혔습니다. 팀원들과 오답이 잦은 유형과 상위 두 보기의 점수 차를 기준으로 재검토할 문항을 골랐습니다.

| 최우수상 시상식 | 최종 순위표 |
| :---: | :---: |
| <a href="https://raw.githubusercontent.com/JuHyeon-Nam/Recycle_VQA_Challenge/master/assets/award_ceremony.jpg"><img src="https://raw.githubusercontent.com/JuHyeon-Nam/Recycle_VQA_Challenge/master/assets/award_ceremony.jpg" alt="최우수상 시상식" width="275"></a> | <a href="https://raw.githubusercontent.com/JuHyeon-Nam/Recycle_VQA_Challenge/master/assets/leaderboard_private.png"><img src="https://raw.githubusercontent.com/JuHyeon-Nam/Recycle_VQA_Challenge/master/assets/leaderboard_private.png" alt="최종 순위표" width="275"></a> |

## 다른 프로젝트

| 프로젝트 | 맡은 일 |
| --- | --- |
| [무인운반로봇 진단·관제](https://github.com/JuHyeon-Nam/ServiceRobot_AI) | 로봇을 선택하면 고장 유형과 먼저 점검할 센서를 보여주는 3D 관제 화면을 개발했습니다. [38초 시연](https://github.com/JuHyeon-Nam/ServiceRobot_AI/blob/main/assets/twin_walkthrough.mp4) · [모델 평가](https://github.com/JuHyeon-Nam/ServiceRobot_AI/blob/main/docs/MODEL_CARD.md) |
| [반도체 공정 불량 탐지](https://github.com/JuHyeon-Nam/semiconductor-process-fault-detection) | 경보 기준에 따라 놓치는 불량과 오경보가 얼마나 달라지는지 SECOM 데이터로 비교했습니다. [평가 결과](https://github.com/JuHyeon-Nam/semiconductor-process-fault-detection/blob/main/reports/model_card.md) |
| [웨이퍼 전기 특성 분석](https://github.com/JuHyeon-Nam/wafer-ai-analyst) | 측정 장비가 저장한 CSV와 엑셀 파일을 읽어 소자별 측정 곡선과 이상 후보를 한 화면에 표시했습니다. |
| [허가온 · 창업 인허가 안내](https://github.com/JuHyeon-Nam/HEOGAON) | 판매 품목이나 시설 정보가 빠졌을 때 AI가 되묻는지, 서류 안내에 근거가 있는지 검증했습니다. [시연 영상](https://youtu.be/qiv1yjfYUZQ) |
| [카치 · 카드 혜택 비교](https://github.com/whtjddlr/carch) | Vue로 소비 분석 화면을 만들고 팀원이 개발한 API를 연결해 보유 카드와 추천 카드의 예상 혜택을 비교했습니다. |

<details>
<summary>다른 프로젝트 화면 펼치기</summary>

**무인운반로봇 진단·관제**

| 로봇 관제 화면 | 고장 진단에 쓰인 센서 특징 |
| :---: | :---: |
| <a href="https://raw.githubusercontent.com/JuHyeon-Nam/ServiceRobot_AI/main/assets/twin_workspace.png"><img src="https://raw.githubusercontent.com/JuHyeon-Nam/ServiceRobot_AI/main/assets/twin_workspace.png" alt="로봇 관제 화면" width="275"></a> | <a href="https://raw.githubusercontent.com/JuHyeon-Nam/ServiceRobot_AI/main/assets/feature_importance.png"><img src="https://raw.githubusercontent.com/JuHyeon-Nam/ServiceRobot_AI/main/assets/feature_importance.png" alt="고장 진단에 쓰인 센서 특징" width="275"></a> |

**반도체 공정 불량 탐지**

| 경보 기준에 따른 성능 | 불량 탐지와 오경보 건수 |
| :---: | :---: |
| <a href="https://raw.githubusercontent.com/JuHyeon-Nam/semiconductor-process-fault-detection/main/reports/figures/threshold_tradeoff.png"><img src="https://raw.githubusercontent.com/JuHyeon-Nam/semiconductor-process-fault-detection/main/reports/figures/threshold_tradeoff.png" alt="경보 기준에 따른 성능" width="275"></a> | <a href="https://raw.githubusercontent.com/JuHyeon-Nam/semiconductor-process-fault-detection/main/reports/figures/confusion_matrix_best.png"><img src="https://raw.githubusercontent.com/JuHyeon-Nam/semiconductor-process-fault-detection/main/reports/figures/confusion_matrix_best.png" alt="불량 탐지와 오경보 건수" width="275"></a> |

**Wafer AI Analyst**

| 측정 결과 요약 | 소자별 측정 특징 |
| :---: | :---: |
| <a href="https://raw.githubusercontent.com/JuHyeon-Nam/wafer-ai-analyst/main/docs/assets/dashboard_summary.png"><img src="https://raw.githubusercontent.com/JuHyeon-Nam/wafer-ai-analyst/main/docs/assets/dashboard_summary.png" alt="측정 결과 요약" width="275"></a> | <a href="https://raw.githubusercontent.com/JuHyeon-Nam/wafer-ai-analyst/main/docs/assets/feature_table_preview.png"><img src="https://raw.githubusercontent.com/JuHyeon-Nam/wafer-ai-analyst/main/docs/assets/feature_table_preview.png" alt="소자별 측정 특징" width="275"></a> |

**허가온 · 창업 인허가 안내**

| 창업 인허가 진단 | 준비 서류 안내 |
| :---: | :---: |
| <a href="https://raw.githubusercontent.com/JuHyeon-Nam/JuHyeon-Nam/main/heogaon-diagnosis-app.png"><img src="https://raw.githubusercontent.com/JuHyeon-Nam/JuHyeon-Nam/main/heogaon-diagnosis-app.png" alt="창업 인허가 진단" width="185"></a> | <a href="https://raw.githubusercontent.com/JuHyeon-Nam/JuHyeon-Nam/main/heogaon-documents-app.png"><img src="https://raw.githubusercontent.com/JuHyeon-Nam/JuHyeon-Nam/main/heogaon-documents-app.png" alt="준비 서류 안내" width="185"></a> |

**카치 · 카드 혜택 비교**

| 보유 카드 | 월별 소비 분석 |
| :---: | :---: |
| <a href="https://raw.githubusercontent.com/whtjddlr/carch/81356ac769b7a8ca839a48dcae94e54acb829b40/docs/screenshots/appstore/iphone-6-9/01_cards_home.png"><img src="https://raw.githubusercontent.com/whtjddlr/carch/81356ac769b7a8ca839a48dcae94e54acb829b40/docs/screenshots/appstore/iphone-6-9/01_cards_home.png" alt="보유 카드" width="145"></a> | <a href="https://raw.githubusercontent.com/whtjddlr/carch/81356ac769b7a8ca839a48dcae94e54acb829b40/docs/screenshots/appstore/iphone-6-9/02_analytics.png"><img src="https://raw.githubusercontent.com/whtjddlr/carch/81356ac769b7a8ca839a48dcae94e54acb829b40/docs/screenshots/appstore/iphone-6-9/02_analytics.png" alt="월별 소비 분석" width="145"></a> |

</details>

## 경력과 교육

- **한국생산기술연구원** · 협동로봇 제어 및 제조 AI 현장실습 (2026)
- **자동화 설비 시운전·점검** · PLC 입출력과 센서 신호를 실제 장비 동작과 대조 (2023–2025, 두 차례 근무)
- **정밀 커넥터 생산·검사** · 현미경 검사 및 도면 공차 확인 (2020–2021)
- **소프트웨어융합공학 전공** · 2027년 2월 졸업 예정
- **SSAFY 15기** · AI 챌린지 및 소프트웨어 팀 프로젝트
- 정밀기계 전공(고교) · 반도체시스템 전공 과목 이수 · 경영학사 취득
