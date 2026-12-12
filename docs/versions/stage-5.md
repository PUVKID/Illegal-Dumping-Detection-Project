<!-- ky-reader:start -->
<p align="center"><a href="../../README.md"><img src="../../assets/ky/mark.svg" alt="Home" width="24"/></a> &nbsp; <a href="stage-5.md">한국어</a> &nbsp; · &nbsp; <a href="../../en/README.md">English overview</a> &nbsp; · &nbsp; <a href="https://puvkid.github.io/PUVKID/?lang=ko#project=Illegal-Dumping-Detection-Project&amp;view=doc&amp;file=docs%2Fversions%2Fstage-5.md"><strong>웹에서 보기 ↗</strong></a></p>
<p align="center"><a href="#reading-level-1"><img src="../../assets/ky/l1.svg" alt="Level 1 · Beginner" width="16%"/></a> <a href="#reading-level-2"><img src="../../assets/ky/l2.svg" alt="Level 2 · Explorer" width="16%"/></a> <a href="#reading-level-3"><img src="../../assets/ky/l3.svg" alt="Level 3 · Practitioner" width="16%"/></a> <a href="#reading-level-4"><img src="../../assets/ky/l4.svg" alt="Level 4 · Advanced" width="16%"/></a> <a href="#reading-level-5"><img src="../../assets/ky/l5.svg" alt="Level 5 · Expert" width="16%"/></a></p>
<p align="center"><img src="../../assets/ky/rule.svg" alt="" width="560"/></p>
<!-- ky-reader:end -->

<div align="center">

<a name="-최종최종"></a>

# 최종/최종

최종 보고서는 고정 테스트 150장, 신뢰도 0.17, IoU0.50, ensemble/full 조건을 명시합니다.

**기술 분류:** 학습 성능보고서 · HTML · CSV · 결과 그림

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

최종 보고서는 고정 테스트 150장, 신뢰도 0.17, IoU0.50, ensemble/full 조건을 명시합니다.

### LEVEL 1 · 실제 동작을 따라 읽기

최종 보고서는 고정 테스트 150장, 신뢰도 0.17, IoU0.50, ensemble/full 조건을 명시합니다.

CSV의 정밀도 61.36%·재현율 65.83%·F1 63.52%·mAP50 67.31%·mAP50 –95 45.70%를 읽을 수 있습니다. 정밀도·재현율 90% 목표에는 미달했습니다.

검증에서 모델·일반/분할 추론·신뢰도를 선택한 뒤 테스트를 평가했습니다. 테스트값으로 다시 정책을 고르는 단계와 구분합니다.

객체 탐지의 성능보고서이며 CCTV 투기 행동 정확도나 분류 정확도가 아닙니다.

CSV는 값을 쉼표로 나눈 표 파일입니다.

입력 — 3차의 고정 테스트 150장 결과와 검증에서 선택한 ensemble/full 정책

처리 — 고정 신뢰도 0.17·IoU0.50의 정밀도/재현율과 전체 신뢰도 곡선의 mAP 정리

출력 — 3차 _최종 보고서.html·최종 성능.csv·학습/테스트/탐지 그림

### LEVEL 1 · 준비하고 확인할 것

**HTML을 열 웹 브라우저와 CSV 열람 도구를 사용합니다.**

학습 환경 없이 보고서와 PNG 그림을 읽을 수 있습니다.

성능 보고서/3차 _최종 보고서.html을 열고 같은 폴더의 CSV·곡선을 대조합니다.

#### LEVEL 1 · 이 차수 원래 안내의 세부 조건

#### LEVEL 1 · 배포 사용안내

1.

성능 보고서/3차 _최종 보고서.html을 브라우저로 엽니다.
2. 최종 성능.csv의 비율·퍼센트·평가 조건 열을 함께 읽습니다.
3. 검증임계값·테스트곡선·탐지개수·학습곡선 그림을 보고서 문맥과 대조합니다.
4. 학습에 사용한 추가 자료·중복 검사·고정 시험과 실제 CCTV의 한계를 확인합니다.

### LEVEL 1 · 결과와 주의할 범위

**정밀도·재현율은 검증에서 고른 고정 신뢰도에서 다시 매칭한 값이고 mAP는 전체 신뢰도 곡선으로 계산합니다.**

원본 해상도 평가이므로 이전 축소 입력과 같은 조건의 개선률로 비교하지 않습니다.

| 상황 | 확인할 내용 |
| :--- | :--- |
| **HTML의 그림이 표시되지 않음** | 성능 보고서 폴더의 상대 경로와 PNG 파일을 함께 유지합니다. |
| **정밀도와 mAP의 차이** | 고정 신뢰도에서의 정밀도·재현율과 전체 신뢰도 곡선의 mAP를 구분합니다. |

[자료 폴더](../../%EC%B5%9C%EC%A2%85/%EC%B5%9C%EC%A2%85) · [직전 비교·자료 범위](../comparisons/4-to-final.md) · [이 차수의 원래 전체 상세](#user-content-reading-level-5)


</details>

<details>
<summary><strong>LEVEL 2 · Explorer — 구성과 연결 원리</strong></summary>

<a id="reading-level-2"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## LEVEL 2 - Explorer

### LEVEL 2 · 목적과 구성의 연결

최종 보고서는 고정 테스트 150장, 신뢰도 0.17, IoU0.50, ensemble/full 조건을 명시합니다.

최종 보고서는 고정 테스트 150장, 신뢰도 0.17, IoU0.50, ensemble/full 조건을 명시합니다.

CSV의 정밀도 61.36%·재현율 65.83%·F1 63.52%·mAP50 67.31%·mAP50 –95 45.70%를 읽을 수 있습니다. 정밀도·재현율 90% 목표에는 미달했습니다.

검증에서 모델·일반/분할 추론·신뢰도를 선택한 뒤 테스트를 평가했습니다. 테스트값으로 다시 정책을 고르는 단계와 구분합니다.

객체 탐지의 성능보고서이며 CCTV 투기 행동 정확도나 분류 정확도가 아닙니다.

### LEVEL 2 · 입력에서 출력으로

| 단계 | 내용 |
| :---: | :--- |
| **입력** | 3차의 고정 테스트 150장 결과와 검증에서 선택한 ensemble/full 정책 |
| **처리** | 고정 신뢰도 0.17·IoU0.50의 정밀도/재현율과 전체 신뢰도 곡선의 mAP 정리 |
| **출력** | 3차 _최종 보고서.html·최종 성능.csv·학습/테스트/탐지 그림 |

입력·처리·출력은 위의 같은 자료 흐름을 다른 단계에서 읽는 기준입니다. 처리 조건과 출력의 의미를 함께 확인합니다.

### LEVEL 2 · 설정과 처리 순서의 관계

1.

성능 보고서/3차 _최종 보고서.html을 브라우저로 엽니다.
2. 최종 성능.csv의 비율·퍼센트·평가 조건 열을 함께 읽습니다.
3. 검증임계값·테스트곡선·탐지개수·학습곡선 그림을 보고서 문맥과 대조합니다.
4. 학습에 사용한 추가 자료·중복 검사·고정 시험과 실제 CCTV의 한계를 확인합니다.

HTML을 열 웹 브라우저와 CSV 열람 도구를 사용합니다. 학습 환경 없이 보고서와 PNG 그림을 읽을 수 있습니다.

성능 보고서/3차 _최종 보고서.html을 열고 같은 폴더의 CSV·곡선을 대조합니다.

#### LEVEL 2 · 이 차수 원래 안내의 세부 조건

#### LEVEL 2 · 배포 사용안내

### LEVEL 2 · 관측과 해석을 구분하기

**정밀도·재현율은 검증에서 고른 고정 신뢰도에서 다시 매칭한 값이고 mAP는 전체 신뢰도 곡선으로 계산합니다.**

원본 해상도 평가이므로 이전 축소 입력과 같은 조건의 개선률로 비교하지 않습니다.

| 상황 | 확인할 내용 |
| :--- | :--- |
| **HTML의 그림이 표시되지 않음** | 성능 보고서 폴더의 상대 경로와 PNG 파일을 함께 유지합니다. |
| **정밀도와 mAP의 차이** | 고정 신뢰도에서의 정밀도·재현율과 전체 신뢰도 곡선의 mAP를 구분합니다. |

[자료 폴더](../../%EC%B5%9C%EC%A2%85/%EC%B5%9C%EC%A2%85) · [직전 비교·자료 범위](../comparisons/4-to-final.md) · [이 차수의 원래 전체 상세](#user-content-reading-level-5)


</details>

<details>
<summary><strong>LEVEL 3 · Practitioner — 준비·실행·결과 확인</strong></summary>

<a id="reading-level-3"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## LEVEL 3 - Practitioner

### LEVEL 3 · 이 차수를 준비하는 범위

최종 보고서는 고정 테스트 150장, 신뢰도 0.17, IoU0.50, ensemble/full 조건을 명시합니다.

HTML을 열 웹 브라우저와 CSV 열람 도구를 사용합니다. 학습 환경 없이 보고서와 PNG 그림을 읽을 수 있습니다.

성능 보고서/3차 _최종 보고서.html을 열고 같은 폴더의 CSV·곡선을 대조합니다.

#### LEVEL 3 · 이 차수 원래 안내의 세부 조건

#### LEVEL 3 · 배포 사용안내

### LEVEL 3 · 실제 사용·실험 순서

1.

성능 보고서/3차 _최종 보고서.html을 브라우저로 엽니다.
2. 최종 성능.csv의 비율·퍼센트·평가 조건 열을 함께 읽습니다.
3. 검증임계값·테스트곡선·탐지개수·학습곡선 그림을 보고서 문맥과 대조합니다.
4. 학습에 사용한 추가 자료·중복 검사·고정 시험과 실제 CCTV의 한계를 확인합니다.

| 단계 | 내용 |
| :---: | :--- |
| **입력** | 3차의 고정 테스트 150장 결과와 검증에서 선택한 ensemble/full 정책 |
| **처리** | 고정 신뢰도 0.17·IoU0.50의 정밀도/재현율과 전체 신뢰도 곡선의 mAP 정리 |
| **출력** | 3차 _최종 보고서.html·최종 성능.csv·학습/테스트/탐지 그림 |

### LEVEL 3 · 결과와 실패를 확인하기

**정밀도·재현율은 검증에서 고른 고정 신뢰도에서 다시 매칭한 값이고 mAP는 전체 신뢰도 곡선으로 계산합니다.**

원본 해상도 평가이므로 이전 축소 입력과 같은 조건의 개선률로 비교하지 않습니다.

| 상황 | 확인할 내용 |
| :--- | :--- |
| **HTML의 그림이 표시되지 않음** | 성능 보고서 폴더의 상대 경로와 PNG 파일을 함께 유지합니다. |
| **정밀도와 mAP의 차이** | 고정 신뢰도에서의 정밀도·재현율과 전체 신뢰도 곡선의 mAP를 구분합니다. |

### LEVEL 3 · 실행 전 대조할 차수 조건

최종 보고서는 고정 테스트 150장, 신뢰도 0.17, IoU0.50, ensemble/full 조건을 명시합니다.

CSV의 정밀도 61.36%·재현율 65.83%·F1 63.52%·mAP50 67.31%·mAP50 –95 45.70%를 읽을 수 있습니다. 정밀도·재현율 90% 목표에는 미달했습니다.

검증에서 모델·일반/분할 추론·신뢰도를 선택한 뒤 테스트를 평가했습니다. 테스트값으로 다시 정책을 고르는 단계와 구분합니다.

객체 탐지의 성능보고서이며 CCTV 투기 행동 정확도나 분류 정확도가 아닙니다.

[자료 폴더](../../%EC%B5%9C%EC%A2%85/%EC%B5%9C%EC%A2%85) · [직전 비교·자료 범위](../comparisons/4-to-final.md) · [이 차수의 원래 전체 상세](#user-content-reading-level-5)


</details>

<details>
<summary><strong>LEVEL 4 · Advanced — 구현·설계·실패 처리</strong></summary>

<a id="reading-level-4"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## LEVEL 4 - Advanced

### LEVEL 4 · 설계 의도와 검토 경계

최종 보고서는 고정 테스트 150장, 신뢰도 0.17, IoU0.50, ensemble/full 조건을 명시합니다.

최종 보고서는 고정 테스트 150장, 신뢰도 0.17, IoU0.50, ensemble/full 조건을 명시합니다.

CSV의 정밀도 61.36%·재현율 65.83%·F1 63.52%·mAP50 67.31%·mAP50 –95 45.70%를 읽을 수 있습니다. 정밀도·재현율 90% 목표에는 미달했습니다.

검증에서 모델·일반/분할 추론·신뢰도를 선택한 뒤 테스트를 평가했습니다. 테스트값으로 다시 정책을 고르는 단계와 구분합니다.

객체 탐지의 성능보고서이며 CCTV 투기 행동 정확도나 분류 정확도가 아닙니다.

### LEVEL 4 · 이 차수 구현의 실제 근거

이 문서가 직접 제공하는 구성과 연결은 다음 범위입니다.

최종 보고서는 고정 테스트 150장, 신뢰도 0.17, IoU0.50, ensemble/full 조건을 명시합니다.

| 단계 | 내용 |
| :---: | :--- |
| **입력** | 3차의 고정 테스트 150장 결과와 검증에서 선택한 ensemble/full 정책 |
| **처리** | 고정 신뢰도 0.17·IoU0.50의 정밀도/재현율과 전체 신뢰도 곡선의 mAP 정리 |
| **출력** | 3차 _최종 보고서.html·최종 성능.csv·학습/테스트/탐지 그림 |

### LEVEL 4 · 조건·변경·결과를 함께 검토하기

**HTML을 열 웹 브라우저와 CSV 열람 도구를 사용합니다.**

학습 환경 없이 보고서와 PNG 그림을 읽을 수 있습니다.

성능 보고서/3차 _최종 보고서.html을 열고 같은 폴더의 CSV·곡선을 대조합니다.

#### LEVEL 4 · 이 차수 원래 안내의 세부 조건

#### LEVEL 4 · 배포 사용안내

**정밀도·재현율은 검증에서 고른 고정 신뢰도에서 다시 매칭한 값이고 mAP는 전체 신뢰도 곡선으로 계산합니다.**

원본 해상도 평가이므로 이전 축소 입력과 같은 조건의 개선률로 비교하지 않습니다.

| 상황 | 확인할 내용 |
| :--- | :--- |
| **HTML의 그림이 표시되지 않음** | 성능 보고서 폴더의 상대 경로와 PNG 파일을 함께 유지합니다. |
| **정밀도와 mAP의 차이** | 고정 신뢰도에서의 정밀도·재현율과 전체 신뢰도 곡선의 mAP를 구분합니다. |

### LEVEL 4 · 재현과 전체 비교

1.

성능 보고서/3차 _최종 보고서.html을 브라우저로 엽니다.
2. 최종 성능.csv의 비율·퍼센트·평가 조건 열을 함께 읽습니다.
3. 검증임계값·테스트곡선·탐지개수·학습곡선 그림을 보고서 문맥과 대조합니다.
4. 학습에 사용한 추가 자료·중복 검사·고정 시험과 실제 CCTV의 한계를 확인합니다.

위 구성요소의 입력·출력과 실패 조건을 같은 차수 소스에 연결해 검토합니다. 전체 비교는 추가·수정·삭제와 원래 보관 범위를 구분하는 근거입니다.

[자료 폴더](../../%EC%B5%9C%EC%A2%85/%EC%B5%9C%EC%A2%85) · [직전 비교·자료 범위](../comparisons/4-to-final.md) · [이 차수의 원래 전체 상세](#user-content-reading-level-5)

</details>

<details>
<summary><strong>LEVEL 5 · Expert — 근거·프로토콜·한계 검토</strong></summary>

<a id="reading-level-5"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## LEVEL 5 - Expert

기존의 전체 설명·표·코드·함수 참조·파일별 비교는 아래에 그대로 이어집니다. [자료 폴더](../../%EC%B5%9C%EC%A2%85/%EC%B5%9C%EC%A2%85) · [직전 비교·자료 범위](../comparisons/4-to-final.md) · [이 차수의 원래 전체 상세](#user-content-reading-level-5)
<!-- reading-levels:end -->


[프로젝트](../../README.md) · [전체 차수](../REVISION_INDEX.md) · [원본 자료](../../%EC%B5%9C%EC%A2%85/%EC%B5%9C%EC%A2%85) · [← 이전: 최종/4차](stage-4.md) · [다음: 5차 →](round-5.md)

<a name="-목적과-이-차수의-역할"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 목적과 이 차수의 역할

최종 보고서는 고정 테스트 150장, 신뢰도 0.17, IoU0.50, ensemble/full 조건을 명시합니다.

<a name="features"></a>

<a name="-핵심-기능과-보존-범위"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 핵심 기능과 보존 범위

**항목:** 1

**이 차수에서 확인할 내용:** 최종 보고서는 고정 테스트 150장, 신뢰도 0.17, IoU0.50, ensemble/full 조건을 명시합니다.

**항목:** 2

**이 차수에서 확인할 내용:** CSV의 정밀도 61.36%·재현율 65.83%·F1 63.52%·mAP50 67.31%·mAP50 –95 45.70%를 읽을 수 있습니다. 정밀도·재현율 90% 목표에는 미달했습니다.

**항목:** 3

**이 차수에서 확인할 내용:** 검증에서 모델·일반/분할 추론·신뢰도를 선택한 뒤 테스트를 평가했습니다. 테스트값으로 다시 정책을 고르는 단계와 구분합니다.

**항목:** 4

**이 차수에서 확인할 내용:** 객체 탐지의 성능보고서이며 CCTV 투기 행동 정확도나 분류 정확도가 아닙니다.


<a name="-입력처리출력"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 입력·처리·출력

| 단계 | 내용 |
| :---: | :--- |
| **입력** | 3차의 고정 테스트 150장 결과와 검증에서 선택한 ensemble/full 정책 |
| **처리** | 고정 신뢰도 0.17·IoU0.50의 정밀도/재현율과 전체 신뢰도 곡선의 mAP 정리 |
| **출력** | 3차 _최종 보고서.html·최종 성능.csv·학습/테스트/탐지 그림 |

<a name="usage"></a>

<a name="️-화면과-사용-흐름"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 화면과 사용 흐름

1.

성능 보고서/3차 _최종 보고서.html을 브라우저로 엽니다.
2. 최종 성능.csv의 비율·퍼센트·평가 조건 열을 함께 읽습니다.
3. 검증임계값·테스트곡선·탐지개수·학습곡선 그림을 보고서 문맥과 대조합니다.
4. 학습에 사용한 추가 자료·중복 검사·고정 시험과 실제 CCTV의 한계를 확인합니다.

<a name="structure"></a>

<a name="-실제-자료-구성"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 실제 자료 구성

| 경로 | 자료 종류 |
| :---: | :--- |
| **[성능보고서/](../../%EC%B5%9C%EC%A2%85/%EC%B5%9C%EC%A2%85/%EC%84%B1%EB%8A%A5%EB%B3%B4%EA%B3%A0%EC%84%9C)** | 하위 자료 폴더 |
| **[사용안내.txt](../../%EC%B5%9C%EC%A2%85/%EC%B5%9C%EC%A2%85/%EC%82%AC%EC%9A%A9%EC%95%88%EB%82%B4.txt)** | TXT 파일 |

<a name="setup"></a>

<a name="-설치-환경과-실행사용법"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 설치 환경과 실행·사용법

**HTML을 열 웹 브라우저와 CSV 열람 도구를 사용합니다.**

학습 환경 없이 보고서와 PNG 그림을 읽을 수 있습니다.

성능 보고서/3차 _최종 보고서.html을 열고 같은 폴더의 CSV·곡선을 대조합니다.

<a name="-이-차수-원래-안내의-세부-조건"></a>

### 이 차수 원래 안내의 세부 조건

<a name="-배포-사용안내"></a>

### 배포 사용안내

<a name="results"></a>

<a name="-처리-결과와-출력-읽기"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 처리 결과와 출력 읽기

**정밀도·재현율은 검증에서 고른 고정 신뢰도에서 다시 매칭한 값이고 mAP는 전체 신뢰도 곡선으로 계산합니다.**

원본 해상도 평가이므로 이전 축소 입력과 같은 조건의 개선률로 비교하지 않습니다.

<a name="️-제약과-문제-해결"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 제약과 문제 해결

| 상황 | 확인할 내용 |
| :--- | :--- |
| **HTML의 그림이 표시되지 않음** | 성능 보고서 폴더의 상대 경로와 PNG 파일을 함께 유지합니다. |
| **정밀도와 mAP의 차이** | 고정 신뢰도에서의 정밀도·재현율과 전체 신뢰도 곡선의 mAP를 구분합니다. |

<a name="changes"></a>

<a name="-직전-자료와-전체-비교"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 직전 자료와 전체 비교

최종/4차에서 최종/최종로 이어지는 실제 파일 비교입니다.

[전체 비교·자료 범위](../comparisons/4-to-final.md)

추가·수정·삭제, 주석·공백·개행과 바이너리 크기·해시는 연결된 원래 비교 자료에서 확인합니다.

<details>
<summary><strong>파일별 비교·크기·해시 자세히 보기</strong></summary>

[사용안내 원문](../../최종/최종/사용안내.txt)은 기존 Docker 환경과 클린뷰 실행·결과 위치를 설명합니다. [문서 추가 기록](../changes/2026-11-02-배포사용안내.md)과 [현재 공개본 기준 전체 비교](../comparisons/2026-11-02-deployment-guide.patch)를 확인할 수 있습니다.

원문의 명령을 이번 정리 작업에서 실행하거나 성능을 다시 측정하지 않았습니다.

</details>

[프로젝트](../../README.md) · [전체 차수](../REVISION_INDEX.md) · [원본 자료](../../%EC%B5%9C%EC%A2%85/%EC%B5%9C%EC%A2%85) · [← 이전: 최종/4차](stage-4.md) · [다음: 5차 →](round-5.md)

</details>

