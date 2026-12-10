# PLC 제어 소프트웨어의 모듈화

뮌헨공대 Birgit Vogel-Heuser 교수의 SE 2018 발표자료입니다. 기계·플랜트 제조 기업의 PLC 소프트웨어에서 **모듈화와 재사용이 실제로 어떻게 이루어지는지**를 분석합니다. 모듈화(MMOD), 품질·테스트(MTEST), 시운전·운영·유지보수(MOP)를 나누어 살펴보고, 설문 16건과 전문가의 사례·코드 분석을 함께 사용합니다.

[영상 강의](#영상-강의) · [대표 슬라이드](#대표-슬라이드) · [한국어 전문 미리보기 (18쪽)](./full-text-ko.md) · [한국어 PDF 다운로드](https://github.com/rage147-OwO/plc-modularity-ko/raw/refs/heads/main/plc-modularity-ko.pdf)

## 영상 강의

- **Jakob Sagatowski의 TwinCAT 3 PLC 강의**는 함수 블록과 인터페이스를 이용한 모듈화, PLC 프로젝트의 버전 관리를 다룹니다. [전체 재생목록](https://www.youtube.com/playlist?list=PLimaF0nZKYHz3I3kFP4myaAYjmYk1SowO) · [함수 블록 6a](https://www.youtube.com/watch?v=kd3NY7-IHRk) · [인터페이스 6b](https://www.youtube.com/watch?v=phpFd2UIFwo) · [버전 관리 13강](https://www.youtube.com/watch?v=1g6eYnlzKtA)
- **Siemens의 모듈화 영상 모음**에서는 TIA Portal·SIMATIC AX의 표준 모듈 만들기, 라이브러리 배포와 버전 관리, 모듈 간 의존성 관리를 볼 수 있습니다. [Siemens Modularization 영상 모음](https://contentpath.siemens.com/efficient_engineering/en_modularization) · [TIA University 실습 영상](https://www.siemens.com/en-us/training/tia-university/)

## 발표자료 구성

| 쪽 | 다루는 내용 |
| --- | --- |
| [2쪽](./full-text-ko.md#p02)–[3쪽](./full-text-ko.md#p03) | 실시간 주기, 온라인 변경, 긴 설비 수명 등 PLC의 제약과 모듈화 성숙도 평가 절차 |
| [4쪽](./full-text-ko.md#p04)–[5쪽](./full-text-ko.md#p05) | 연구 질문과 가설, 설문 결과와 전문가 분석을 비교한 검증 |
| [6쪽](./full-text-ko.md#p06)–[8쪽](./full-text-ko.md#p08) | 기계·플랜트 제조의 라이브러리 릴리스 절차 비교, 버전 관리와 변경 추적, 재사용 지표 |
| [9쪽](./full-text-ko.md#p09) | 코드 템플릿과 구성 파일을 쓰는 방법, 파라미터와 매크로를 쓰는 방법의 비교 |
| [10쪽](./full-text-ko.md#p10) | 거버넌스 수준, 분해성·조합성·이해가능성·보호 수준, 교차 호출과 트리형 호출 그래프 비교 |
| [11쪽](./full-text-ko.md#p11)–[14쪽](./full-text-ko.md#p14) | 가설 검증 결과, 산업 현장의 소프트웨어 개발 현황, 후속 연구 |
| [15쪽](./full-text-ko.md#p15)–[18쪽](./full-text-ko.md#p18) | 개발·현장 인력, 코드 규모, 라이브러리·테스트·현장 버전 관리에 관한 설문 문항과 결론 |

## 대표 슬라이드

이미지를 누르면 해당 쪽의 본문과 큰 이미지를 볼 수 있습니다.

| 연구와 진단 방법 | 현장 설계와 운영 사례 |
| --- | --- |
| [![자동화 생산 시스템의 PLC 제약과 연구 동기](./pages/02.webp)](./full-text-ko.md#p02)<br>**2쪽 · PLC의 실시간 주기와 온라인 변경** | [![기계 제조업과 플랜트 제조업의 라이브러리 릴리스 절차](./pages/06.webp)](./full-text-ko.md#p06)<br>**6쪽 · 라이브러리 릴리스 절차 비교** |
| [![자동화 생산 시스템 소프트웨어 성숙도 벤치마크 절차](./pages/03.webp)](./full-text-ko.md#p03)<br>**3쪽 · 설문과 전문가 분석 절차** | [![연속 통합, 코드 생성, 버전 관리 도구 체인의 약점](./pages/07.webp)](./full-text-ko.md#p07)<br>**7쪽 · 도구 체인에서 확인한 약점** |
| [![PLC 모듈화 연구 질문과 가설](./pages/04.webp)](./full-text-ko.md#p04)<br>**4쪽 · 연구 질문과 가설** | [![라이브러리와 버전 관리 등 재사용 전제 조건](./pages/08.webp)](./full-text-ko.md#p08)<br>**8쪽 · 라이브러리와 버전 관리의 역할** |
| [![모듈화 성숙도 벤치마크의 검증 결과](./pages/05.webp)](./full-text-ko.md#p05)<br>**5쪽 · 성숙도 평가 방법의 검증** | [![PLC 코드의 템플릿 기반 구성과 파라미터 기반 구성](./pages/09.webp)](./full-text-ko.md#p09)<br>**9쪽 · 템플릿과 파라미터 기반 구성 비교** |
| [![PLC 모듈화 연구 가설의 검증 결과](./pages/11.webp)](./full-text-ko.md#p11)<br>**11쪽 · 가설별 검증 결과** | [![교차 호출이 잦은 구조와 트리형 구조의 호출 그래프](./pages/10.webp)](./full-text-ko.md#p10)<br>**10쪽 · 교차 호출과 트리형 호출 비교** |
| [![모듈화 성숙도를 평가하는 설문 문항](./pages/16.webp)](./full-text-ko.md#p16)<br>**16쪽 · 모듈화 점검 문항** | [![품질과 테스트 및 시운전과 유지보수 평가 문항](./pages/17.webp)](./full-text-ko.md#p17)<br>**17쪽 · 테스트와 현장 유지보수 점검 문항** |

## 설비 SW 현황에 적용할 질문

| 확인 항목 | 우리 코드와 현장에서 확인할 내용 | 참고 쪽 |
| --- | --- | --- |
| 호출 의존성 | 고객 옵션을 하나 바꾸면 어떤 PLC 블록과 공통 모듈이 함께 바뀌는가? 호출과 전역 데이터 접근을 표시했을 때 영향 범위를 따라갈 수 있는가? | [10쪽](./full-text-ko.md#p10) |
| 라이브러리와 현장 버전 | 릴리스한 라이브러리 버전, 장비에 설치한 버전, 현장 변경 이력이 서로 연결되는가? | [6쪽](./full-text-ko.md#p06)–[8쪽](./full-text-ko.md#p08) |
| 옵션 구성 방식 | 템플릿과 설정 파일로 생성할 옵션, 시운전 때 확정할 옵션, 운전 중 선택할 옵션을 구분할 수 있는가? | [9쪽](./full-text-ko.md#p09) |
| 시험과 유지보수 | 라이브러리 블록을 추가할 때 품질 관문과 시험 시나리오가 있는가? 서비스팀에서 고객 설비의 최신 상태를 조회할 수 있는가? | [16쪽](./full-text-ko.md#p16)–[17쪽](./full-text-ko.md#p17) |

9쪽의 사례는 **PLC 코드를 생성하거나 가져오는 단계**에서의 구성 방식입니다. 운전 중 옵션을 전환하는 설계를 검토할 때는 2쪽의 실시간·온라인 변경 제약과 10쪽의 호출 의존성을 함께 확인할 수 있습니다.

## 출처

Birgit Vogel-Heuser, *Modularity and Architecture of PLC-based Software for Automated Production Systems: An Analysis in Industrial Companies*, SE 2018. 표와 도식의 배치는 번역 PDF의 페이지 이미지에 보존했습니다. 일부 그림 속 영문과 고유명사는 원문 표기를 유지했습니다. [뮌헨공대 원본 발표자료](https://www.mec.ed.tum.de/fileadmin/w00cbp/ais/Temp/Modularity_and_architecture_of_PLC-based_software.pdf)
