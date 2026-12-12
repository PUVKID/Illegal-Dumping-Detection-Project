<!-- ky-reader:start -->
<p align="center"><a href="../../README.md"><img src="../../assets/ky/mark.svg" alt="Home" width="24"/></a> &nbsp; <a href="stage-4.md">한국어</a> &nbsp; · &nbsp; <a href="../../en/README.md">English overview</a> &nbsp; · &nbsp; <a href="https://puvkid.github.io/PUVKID/?lang=ko#project=Illegal-Dumping-Detection-Project&amp;view=doc&amp;file=docs%2Fversions%2Fstage-4.md"><strong>웹에서 보기 ↗</strong></a></p>
<p align="center"><a href="#reading-level-1"><img src="../../assets/ky/l1.svg" alt="Level 1 · Beginner" width="16%"/></a> <a href="#reading-level-2"><img src="../../assets/ky/l2.svg" alt="Level 2 · Explorer" width="16%"/></a> <a href="#reading-level-3"><img src="../../assets/ky/l3.svg" alt="Level 3 · Practitioner" width="16%"/></a> <a href="#reading-level-4"><img src="../../assets/ky/l4.svg" alt="Level 4 · Advanced" width="16%"/></a> <a href="#reading-level-5"><img src="../../assets/ky/l5.svg" alt="Level 5 · Expert" width="16%"/></a></p>
<p align="center"><img src="../../assets/ky/rule.svg" alt="" width="560"/></p>
<!-- ky-reader:end -->

<div align="center">

<a name="-최종4차"></a>

# 최 종/4차

최종 앙상블의 단일 프레임 표시와 문서 PDF 렌더 작업을 보관합니다.

**기술 분류:** 단일 프레임 확인 · 문서 렌더 부분 자료

[핵심 기능](#features) · [사용 흐름](#usage) · [자료 구성](#structure) · [준비와 실행](#setup) · [결과 읽기](#results) · [직전 변경](#changes)

</div>
<!-- reading-levels:start -->
[LEVEL 1 - Beginner](#user-content-reading-level-1) · [LEVEL 2 - Explorer](#user-content-reading-level-2) · [LEVEL 3 - Practitioner](#user-content-reading-level-3) · [LEVEL 4 - Advanced](#user-content-reading-level-4) · [LEVEL 5 - Expert](#user-content-reading-level-5)

프로젝트 전체의 설명은 [LEVEL 1 - Beginner](../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A81.md)부터 [LEVEL 5 - Expert](../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A85.md)까지 같은 범위로 연결됩니다.

<details open>
<summary><strong>LEVEL 1 · Beginner — 목적과 동작부터</strong></summary>

<a id="reading-level-1"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## LEVEL 1 - Beginner

### LEVEL 1 · 이 자료가 하는 일과 달라진 점

최종 앙상블의 단일 프레임 표시와 문서 PDF 렌더 작업을 보관합니다.

### LEVEL 1 · 실제 동작을 따라 읽기

최종 앙상블의 단일 프레임 표시와 문서 PDF 렌더 작업을 보관합니다.

3차 모델의 출력과 문서를 설명 자료로 정리한 단계입니다.

- make_frame은 selected_model의 ensemble/policy/conf로 첫 영상 프레임을 예측하고 사람 상단 영역에 블러를 적용한 설명 PNG를 만듭니다. - 그림에는 단일 프레임 기능 확인·투기 사건 판정 결과 아님을 명시하고 test_metrics_recomputed를 False로 기록합니다. - render_with_word는 문서 렌더러의 PDF 변환을 Word 호출로 연결합니다. 학습이나 테스트 지표 계산 코드가 아닙니다.

3차 모델의 단일 프레임 결과와 문서를 정리했습니다.


입력 — 고정 컨테이너의 첫 MP4 프레임·selected_model.json·기존 가중치

처리 — 앙상블 쓰레기 탐지와 사람 검출 → 상단 40% 블러 → PNG/JSON 기록

출력 — 단일 프레임 그림과 프레임_확인.json

### LEVEL 1 · 준비하고 확인할 것

**make_frame.py는 원래 Docker 컨테이너2026-2와/root/환경 PBL/trash_round3를 고정 참조합니다.**

기존 모델·동영상·글꼴과 Docker 환경 없이 독립 실행되지 않습니다.

관련 파일을 아래 링크에서 열어 순서대로 대조합니다.

1. 실제 자료 구성에서 필요한 원문 파일을 엽니다.
2. 고유 설명에 적힌 입력 조건·경로·대상을 확인합니다.
3. 연결된 비교와 기록의 관측 범위를 대조합니다.

### LEVEL 1 · 결과와 주의할 범위

**test_metrics_recomputed =False로 시험 지표를 재계산하지 않습니다.**

한 프레임의 객체 상자는 투기 사건 판정 성적이 아닙니다.

| 상황 | 확인할 내용 |
| :---: | :--- |
| **실행 자료가 부족함** | 이 묶음의 보존 범위와 원래 참조 차수를 확인합니다. |
| **결과 범위 해석** | 자료 열람·기능 확인·실험 성적을 각각 구분합니다. |

[자료 폴더](../../%EC%B5%9C%EC%A2%85/4%EC%B0%A8) · [직전 비교·자료 범위](../comparisons/3-to-4.md) · [이 차수의 원래 전체 상세](#user-content-reading-level-5)


</details>

<details>
<summary><strong>LEVEL 2 · Explorer — 구성과 연결 원리</strong></summary>

<a id="reading-level-2"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## LEVEL 2 - Explorer

### LEVEL 2 · 목적과 구성의 연결

최종 앙상블의 단일 프레임 표시와 문서 PDF 렌더 작업을 보관합니다.

최종 앙상블의 단일 프레임 표시와 문서 PDF 렌더 작업을 보관합니다.

3차 모델의 출력과 문서를 설명 자료로 정리한 단계입니다.

- make_frame은 selected_model의 ensemble/policy/conf로 첫 영상 프레임을 예측하고 사람 상단 영역에 블러를 적용한 설명 PNG를 만듭니다. - 그림에는 단일 프레임 기능 확인·투기 사건 판정 결과 아님을 명시하고 test_metrics_recomputed를 False로 기록합니다. - render_with_word는 문서 렌더러의 PDF 변환을 Word 호출로 연결합니다. 학습이나 테스트 지표 계산 코드가 아닙니다.

3차 모델의 단일 프레임 결과와 문서를 정리했습니다.

### LEVEL 2 · 입력에서 출력으로

| 단계 | 내용 |
| :---: | :--- |
| **입력** | 고정 컨테이너의 첫 MP4 프레임·selected_model.json·기존 가중치 |
| **처리** | 앙상블 쓰레기 탐지와 사람 검출 → 상단 40% 블러 → PNG/JSON 기록 |
| **출력** | 단일 프레임 그림과 프레임_확인.json |

입력·처리·출력은 위의 같은 자료 흐름을 다른 단계에서 읽는 기준입니다. 처리 조건과 출력의 의미를 함께 확인합니다.

### LEVEL 2 · 설정과 처리 순서의 관계

1.

실제 자료 구성에서 필요한 원문 파일을 엽니다.
2. 고유 설명에 적힌 입력 조건·경로·대상을 확인합니다.
3. 연결된 비교와 기록의 관측 범위를 대조합니다.

make_frame.py는 원래 Docker 컨테이너2026-2와/root/환경 PBL/trash_round3를 고정 참조합니다. 기존 모델·동영상·글꼴과 Docker 환경 없이 독립 실행되지 않습니다.

관련 파일을 아래 링크에서 열어 순서대로 대조합니다.

### LEVEL 2 · 관측과 해석을 구분하기

**test_metrics_recomputed =False로 시험 지표를 재계산하지 않습니다.**

한 프레임의 객체 상자는 투기 사건 판정 성적이 아닙니다.

| 상황 | 확인할 내용 |
| :---: | :--- |
| **실행 자료가 부족함** | 이 묶음의 보존 범위와 원래 참조 차수를 확인합니다. |
| **결과 범위 해석** | 자료 열람·기능 확인·실험 성적을 각각 구분합니다. |

[자료 폴더](../../%EC%B5%9C%EC%A2%85/4%EC%B0%A8) · [직전 비교·자료 범위](../comparisons/3-to-4.md) · [이 차수의 원래 전체 상세](#user-content-reading-level-5)


</details>

<details>
<summary><strong>LEVEL 3 · Practitioner — 준비·실행·결과 확인</strong></summary>

<a id="reading-level-3"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## LEVEL 3 - Practitioner

### LEVEL 3 · 이 차수를 준비하는 범위

최종 앙상블의 단일 프레임 표시와 문서 PDF 렌더 작업을 보관합니다.

make_frame.py는 원래 Docker 컨테이너2026-2와/root/환경 PBL/trash_round3를 고정 참조합니다. 기존 모델·동영상·글꼴과 Docker 환경 없이 독립 실행되지 않습니다.

관련 파일을 아래 링크에서 열어 순서대로 대조합니다.

### LEVEL 3 · 실제 사용·실험 순서

1.

실제 자료 구성에서 필요한 원문 파일을 엽니다.
2. 고유 설명에 적힌 입력 조건·경로·대상을 확인합니다.
3. 연결된 비교와 기록의 관측 범위를 대조합니다.

| 단계 | 내용 |
| :---: | :--- |
| **입력** | 고정 컨테이너의 첫 MP4 프레임·selected_model.json·기존 가중치 |
| **처리** | 앙상블 쓰레기 탐지와 사람 검출 → 상단 40% 블러 → PNG/JSON 기록 |
| **출력** | 단일 프레임 그림과 프레임_확인.json |

### LEVEL 3 · 결과와 실패를 확인하기

**test_metrics_recomputed =False로 시험 지표를 재계산하지 않습니다.**

한 프레임의 객체 상자는 투기 사건 판정 성적이 아닙니다.

| 상황 | 확인할 내용 |
| :---: | :--- |
| **실행 자료가 부족함** | 이 묶음의 보존 범위와 원래 참조 차수를 확인합니다. |
| **결과 범위 해석** | 자료 열람·기능 확인·실험 성적을 각각 구분합니다. |

### LEVEL 3 · 실행 전 대조할 차수 조건

최종 앙상블의 단일 프레임 표시와 문서 PDF 렌더 작업을 보관합니다.

3차 모델의 출력과 문서를 설명 자료로 정리한 단계입니다.

- make_frame은 selected_model의 ensemble/policy/conf로 첫 영상 프레임을 예측하고 사람 상단 영역에 블러를 적용한 설명 PNG를 만듭니다. - 그림에는 단일 프레임 기능 확인·투기 사건 판정 결과 아님을 명시하고 test_metrics_recomputed를 False로 기록합니다. - render_with_word는 문서 렌더러의 PDF 변환을 Word 호출로 연결합니다. 학습이나 테스트 지표 계산 코드가 아닙니다.

3차 모델의 단일 프레임 결과와 문서를 정리했습니다.

[자료 폴더](../../%EC%B5%9C%EC%A2%85/4%EC%B0%A8) · [직전 비교·자료 범위](../comparisons/3-to-4.md) · [이 차수의 원래 전체 상세](#user-content-reading-level-5)


</details>

<details>
<summary><strong>LEVEL 4 · Advanced — 구현·설계·실패 처리</strong></summary>

<a id="reading-level-4"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## LEVEL 4 - Advanced

### LEVEL 4 · 설계 의도와 검토 경계

최종 앙상블의 단일 프레임 표시와 문서 PDF 렌더 작업을 보관합니다.

최종 앙상블의 단일 프레임 표시와 문서 PDF 렌더 작업을 보관합니다.

3차 모델의 출력과 문서를 설명 자료로 정리한 단계입니다.

- make_frame은 selected_model의 ensemble/policy/conf로 첫 영상 프레임을 예측하고 사람 상단 영역에 블러를 적용한 설명 PNG를 만듭니다. - 그림에는 단일 프레임 기능 확인·투기 사건 판정 결과 아님을 명시하고 test_metrics_recomputed를 False로 기록합니다. - render_with_word는 문서 렌더러의 PDF 변환을 Word 호출로 연결합니다. 학습이나 테스트 지표 계산 코드가 아닙니다.

3차 모델의 단일 프레임 결과와 문서를 정리했습니다.

### LEVEL 4 · 이 차수 구현의 실제 근거

| 파일 | 원문에 정의된 역할·구성 |
| :--- | :--- |
| **[_작업/make_frame.py](../../%EC%B5%9C%EC%A2%85/4%EC%B0%A8/_%EC%9E%91%EC%97%85/make_frame.py)** | 소스 본문과 설정을 함께 읽는 구성요소 |

| 단계 | 내용 |
| :---: | :--- |
| **입력** | 고정 컨테이너의 첫 MP4 프레임·selected_model.json·기존 가중치 |
| **처리** | 앙상블 쓰레기 탐지와 사람 검출 → 상단 40% 블러 → PNG/JSON 기록 |
| **출력** | 단일 프레임 그림과 프레임_확인.json |

### LEVEL 4 · 조건·변경·결과를 함께 검토하기

**make_frame.py는 원래 Docker 컨테이너2026-2와/root/환경 PBL/trash_round3를 고정 참조합니다.**

기존 모델·동영상·글꼴과 Docker 환경 없이 독립 실행되지 않습니다.

관련 파일을 아래 링크에서 열어 순서대로 대조합니다.

test_metrics_recomputed =False로 시험 지표를 재계산하지 않습니다. 한 프레임의 객체 상자는 투기 사건 판정 성적이 아닙니다.

| 상황 | 확인할 내용 |
| :---: | :--- |
| **실행 자료가 부족함** | 이 묶음의 보존 범위와 원래 참조 차수를 확인합니다. |
| **결과 범위 해석** | 자료 열람·기능 확인·실험 성적을 각각 구분합니다. |

### LEVEL 4 · 재현과 전체 비교

1.

실제 자료 구성에서 필요한 원문 파일을 엽니다.
2. 고유 설명에 적힌 입력 조건·경로·대상을 확인합니다.
3. 연결된 비교와 기록의 관측 범위를 대조합니다.

위 구성요소의 입력·출력과 실패 조건을 같은 차수 소스에 연결해 검토합니다. 전체 비교는 추가·수정·삭제와 원래 보관 범위를 구분하는 근거입니다.

[자료 폴더](../../%EC%B5%9C%EC%A2%85/4%EC%B0%A8) · [직전 비교·자료 범위](../comparisons/3-to-4.md) · [이 차수의 원래 전체 상세](#user-content-reading-level-5)

</details>

<details>
<summary><strong>LEVEL 5 · Expert — 근거·프로토콜·한계 검토</strong></summary>

<a id="reading-level-5"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## LEVEL 5 - Expert

기존의 전체 설명·표·코드·함수 참조·파일별 비교는 아래에 그대로 이어집니다. [자료 폴더](../../%EC%B5%9C%EC%A2%85/4%EC%B0%A8) · [직전 비교·자료 범위](../comparisons/3-to-4.md) · [이 차수의 원래 전체 상세](#user-content-reading-level-5)
<!-- reading-levels:end -->


[프로젝트](../../README.md) · [전체 차수](../REVISION_INDEX.md) · [원본 자료](../../%EC%B5%9C%EC%A2%85/4%EC%B0%A8) · [← 이전: 최종/3차](stage-3.md) · [다음: 최종/최종 →](stage-5.md)

<a name="-목적과-이-차수의-역할"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 목적과 이 차수의 역할

최종 앙상블의 단일 프레임 표시와 문서 PDF 렌더 작업을 보관합니다.

<a name="features"></a>

<a name="-핵심-기능과-보존-범위"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 핵심 기능과 보존 범위

**항목:** 1

**이 차수에서 확인할 내용:** 최종 앙상블의 단일 프레임 표시와 문서 PDF 렌더 작업을 보관합니다.

**항목:** 2

**이 차수에서 확인할 내용:** 3차 모델의 출력과 문서를 설명 자료로 정리한 단계입니다.

**항목:** 3

**이 차수에서 확인할 내용:** - make_frame은 selected_model의 ensemble/policy/conf로 첫 영상 프레임을 예측하고 사람 상단 영역에 블러를 적용한 설명 PNG를 만듭니다. - 그림에는 단일 프레임 기능 확인·투기 사건 판정 결과 아님을 명시하고 test_metrics_recomputed를 False로 기록합니다. - render_with_word는 문서 렌더러의 PDF 변환을 Word 호출로 연결합니다.

학습이나 테스트 지표 계산 코드가 아닙니다.

**항목:** 4

**이 차수에서 확인할 내용:** 3차 모델의 단일 프레임 결과와 문서를 정리했습니다.


<a name="-입력처리출력"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 입력·처리·출력

| 단계 | 내용 |
| :---: | :--- |
| **입력** | 고정 컨테이너의 첫 MP4 프레임·selected_model.json·기존 가중치 |
| **처리** | 앙상블 쓰레기 탐지와 사람 검출 → 상단 40% 블러 → PNG/JSON 기록 |
| **출력** | 단일 프레임 그림과 프레임_확인.json |

<a name="usage"></a>

<a name="️-화면과-사용-흐름"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 화면과 사용 흐름

1.

실제 자료 구성에서 필요한 원문 파일을 엽니다.
2. 고유 설명에 적힌 입력 조건·경로·대상을 확인합니다.
3. 연결된 비교와 기록의 관측 범위를 대조합니다.

<a name="structure"></a>

<a name="-실제-자료-구성"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 실제 자료 구성

| 경로 | 자료 종류 |
| :---: | :--- |
| **[_작업/](../../%EC%B5%9C%EC%A2%85/4%EC%B0%A8/_%EC%9E%91%EC%97%85)** | 하위 자료 폴더 |
| **[README.md](../../%EC%B5%9C%EC%A2%85/4%EC%B0%A8/README.md)** | MD 파일 |

<a name="-주요-모듈과-코드-읽기"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 주요 모듈과 코드 읽기

| 파일 | 원문에 정의된 역할·구성 |
| :--- | :--- |
| **[_작업/make_frame.py](../../%EC%B5%9C%EC%A2%85/4%EC%B0%A8/_%EC%9E%91%EC%97%85/make_frame.py)** | 소스 본문과 설정을 함께 읽는 구성요소 |

<a name="setup"></a>

<a name="-설치-환경과-실행사용법"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 설치 환경과 실행·사용법

**make_frame.py는 원래 Docker 컨테이너2026-2와/root/환경 PBL/trash_round3를 고정 참조합니다.**

기존 모델·동영상·글꼴과 Docker 환경 없이 독립 실행되지 않습니다.

관련 파일을 아래 링크에서 열어 순서대로 대조합니다.

<a name="results"></a>

<a name="-처리-결과와-출력-읽기"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 처리 결과와 출력 읽기

**test_metrics_recomputed =False로 시험 지표를 재계산하지 않습니다.**

한 프레임의 객체 상자는 투기 사건 판정 성적이 아닙니다.

<a name="️-제약과-문제-해결"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 제약과 문제 해결

| 상황 | 확인할 내용 |
| :---: | :--- |
| **실행 자료가 부족함** | 이 묶음의 보존 범위와 원래 참조 차수를 확인합니다. |
| **결과 범위 해석** | 자료 열람·기능 확인·실험 성적을 각각 구분합니다. |

<a name="changes"></a>

<a name="-직전-자료와-전체-비교"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 직전 자료와 전체 비교

최종/3차에서 최종/4차로 이어지는 실제 파일 비교입니다.

[전체 비교·자료 범위](../comparisons/3-to-4.md)

추가·수정·삭제, 주석·공백·개행과 바이너리 크기·해시는 연결된 원래 비교 자료에서 확인합니다.

</details>

