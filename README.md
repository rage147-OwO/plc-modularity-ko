# PLC 제어 소프트웨어의 모듈화

뮌헨공대 Birgit Vogel-Heuser 교수의 SE 2018 발표자료를 한국어로 번역한 PDF입니다. 장비·플랜트 제조 기업의 PLC 소프트웨어에서 모듈화와 재사용을 어떻게 분석했는지 설명합니다.

[한국어 번역 PDF (18쪽)](./plc-modularity-ko.pdf) · [한국어 전문 Markdown (18쪽)](./full-text-ko.md)

## 먼저 볼 쪽

| PDF 쪽 | 내용 |
| --- | --- |
| 3 | 연구 대상과 조사·사례 분석 방식 |
| 6–8 | 라이브러리 배포, 버전 관리 및 변경 추적 |
| 9 | 템플릿·파라미터 기반 PLC 코드 구성 절차 |
| 10 | 교차 호출이 많은 구조와 트리형 호출 구조 비교 |

설비 소프트웨어를 검토할 때는 장비별 옵션 하나를 바꿀 경우 어떤 모듈이 함께 영향을 받는지 호출 구조로 확인할 수 있습니다. 9쪽의 두 사례는 PLC 코드를 생성하는 단계에서 옵션을 구성하는 방식을 보여줍니다.

## 출처

Birgit Vogel-Heuser, *Modularity and Architecture of PLC-based Software for Automated Production Systems: An Analysis in Industrial Companies*, SE 2018. 원문의 슬라이드 순서와 도표를 유지하고 문구를 한국어로 번역했습니다. 한글 글꼴과 줄바꿈을 조정했으며, 일부 그림 속 영문 및 고유명사는 원문 표기를 유지했습니다. [뮌헨공대 원본 발표자료](https://www.mec.ed.tum.de/fileadmin/w00cbp/ais/Temp/Modularity_and_architecture_of_PLC-based_software.pdf)
