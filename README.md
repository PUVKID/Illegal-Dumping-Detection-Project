<!-- ky-reader:start -->
<p align="center"><img src="assets/ky/mark.svg" alt="" width="54"/></p>
<a name="illegal-dumping-detection-project"></a>
<h1 align="center" id="project-title">Illegal Dumping Detection Project</h1>
<p align="center">물체의 정지 시간과 사람의 이동을 연결해 의심 장면을 찾습니다.</p>
<p align="center"><a href="README.md">한국어</a> &nbsp; · &nbsp; <a href="en/README.md">English</a> &nbsp; · &nbsp; <a href="https://puvkid.github.io/PUVKID/?lang=ko#project=Illegal-Dumping-Detection-Project"><strong>웹에서 보기 ↗</strong></a></p>
<p align="center"><a href="docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A81.md"><img src="assets/ky/l1.svg" alt="Level 1 · Beginner" width="16%"/></a> <a href="docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A82.md"><img src="assets/ky/l2.svg" alt="Level 2 · Explorer" width="16%"/></a> <a href="docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A83.md"><img src="assets/ky/l3.svg" alt="Level 3 · Practitioner" width="16%"/></a> <a href="docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A84.md"><img src="assets/ky/l4.svg" alt="Level 4 · Advanced" width="16%"/></a> <a href="docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A85.md"><img src="assets/ky/l5.svg" alt="Level 5 · Expert" width="16%"/></a></p>
<p align="center"><img src="assets/ky/rule.svg" alt="" width="560"/></p>
<!-- ky-reader:end -->

<a name="-illegal-dumping-detection-project"></a>



물체의 정지 시간과 사람의 이탈을 분석해 불법투기 의심 이벤트를 찾습니다.

<!-- project-levels:start -->

<img src="assets/ky/section.svg" width="46" height="5" alt=""/>

## 읽는 수준 선택

| 수준 | 이 안내에서 읽을 내용 |
| :--- | :--- |
| **[LEVEL 1 - Beginner](docs/읽기안내/레벨1.md)** | 낯선 용어를 풀어 쓰며 실제 동작·예시·오해하기 쉬운 범위를 읽습니다. |
| **[LEVEL 2 - Explorer](docs/읽기안내/레벨2.md)** | 입력·처리·출력과 기능 사이의 연결, 차수 변화를 따라갑니다. |
| **[LEVEL 3 - Practitioner](docs/읽기안내/레벨3.md)** | 준비 조건·사용 순서·설정·결과 및 실패 확인 방법을 읽습니다. |
| **[LEVEL 4 - Advanced](docs/읽기안내/레벨4.md)** | 모듈 설계·상태 전이·검증 경계와 구현 선택을 검토합니다. |
| **[LEVEL 5 - Expert](docs/읽기안내/레벨5.md)** | 실제 코드·프로토콜·설정값·전체 비교와 측정 근거를 대조합니다. |

모든 안내는 같은 프로젝트와 전체 차수를 다룹니다. 기존 상세 본문은 아래에 계속 보존합니다.
<!-- project-levels:end -->


**기술 분류:** 컴퓨터 비전 › 객체 검출·추적 › 정지·주변 사람 조건의 이벤트 후보

`Python`
`YOLO`
`OpenCV`
`Docker`

[빠른 시작](#quick-start) · [저장소 구성](#repository-structure) · [데이터 구성](#data-settings)

[핵심 구성](#input-processing-output)

<a name="implementation-details"></a>

<a name="-데이터학습화면복구보고서를-나눈-구성"></a>

<img src="assets/ky/section.svg" width="46" height="5" alt=""/>

## 데이터·학습·화면·복구·보고서를 나눈 구성

초기 1·2차는 데이터 준비와 탐지 실험 노트북입니다.

최종/3차는 `data_pipeline.py`·`train_round3.py`·`inference.py`로 데이터·학습·추론을 나누고 `backend.py`·`launcher.py`와 화면을 연결합니다.

최종/4차는 기존 앙상블의 단일 프레임 확인 도구, 최종/최종은 HTML·CSV 성능 보고서입니다.

자료 종류가 달라 동일한 학습 실행 절차를 적용하지 않습니다.

7차의 `prepare_dataset.py`·`train_pipeline.py`·`worker.py`는 출처·준비·후보 학습을 연결합니다. training.json의 seed는 20261030이며 후보당 6시간, GPU 여유 18,000MiB·대기 7,200초, 체크포인트 여유 8GiB를 설정합니다. diverse_coco26l 후보는 이미지 960·batch4·60epoch·patience12·lr0 =0.0005, small_l_p2는 1280·batch2·45epoch·patience12·lr0 =0.0001을 구성합니다.

값은 계획이며 실제 완료 에폭과 다릅니다.

검증 선택은 TACO의 min(precision,recall)·F1과 PlastOPol의 min(precision,recall)·AP50 순서를 사용하고 동률에는 기준 모델을 유지합니다. full/full_grid3 정책을 검토하며 평가 이미지 1280·conf floor0.001·NMS IoU0.5·최대 1000개 탐지를 설정합니다.

다운로드·최소 여유 공간은 각각 100GiB입니다.

기존 평가와 독립 외부 평가의 출처·분할을 함께 읽어야합니다.

8·10차 화면은 7차 작업 상태를 읽어 현재 단계·대기·오류·재시도를 표시합니다. 9차는 상태 파일 교체 권한 오류 뒤 수신을 재개한 기록이고, 11차는 원래 7차의 동결 파일 16개를 확인하는 복구 도구입니다. 12차는 실험 종료와 결과·가중치 해시를 확인하고 report_core·report_outputs·watcher로 Word/PDF를 만드는 후처리 구성입니다.

화면이나 복구 도구 실행이 학습 완료를 뜻하지 않습니다.

3차 최종 보고서의 고정 테스트 150장·conf0.17·IoU0.50·ensemble/full 조건에서는 정밀도 61.36%·재현율 65.83%·F1 63.52%·mAP50 67.31%·mAP50 –95 45.70%를 기록했습니다.

목표 90%와 구분하며, 객체 탐지 수치는 CCTV 투기 행동 판정 정확도가 아닙니다. 단일 프레임 그림 역시 행동 판정이나 시험 지표 재계산 결과가 아닙니다.

[각 차수의 코드·조건·관측·전체 비교](docs/REVISION_INDEX.md)


<a name="️-차수별-개발-흐름"></a>

<img src="assets/ky/section.svg" width="46" height="5" alt=""/>

## 차수별 개발 흐름

[**1차부터 14차·최종까지 보기 →**](docs/REVISION_INDEX.md)

<img src="assets/ky/section.svg" width="46" height="5" alt=""/>

## 공개 차수와 비교

비교는 공개 저장소의 각 하위 폴더를 상대 경로로 맞춘 실제 바이트 기준이며 용도가 다른 자료 사이의 차이는 성능 변화를 뜻하지 않습니다.

데이터·실행 상태 등 민감 가능 자료는 원문을 비교 패치에 복제하지 않고 크기와 해시로 표시합니다. 6차는 5차 전체가 아닌 변경 전 일부 파일을 보존합니다. 7차 비교는 아래 문서에 적힌 기준 커밋 시점입니다.

| 차수·자료 | 자료 |
| :---: | :--- |
| **1차** | 자료 폴더·원본 [자료 폴더](1%EC%B0%A8)<br>상세 설명 [상세 설명](docs/versions/stage-1.md)<br>직전 비교·범위 [전체 비교·범위](docs/comparisons/initial.md) |
| **2차** | 자료 폴더·원본 [자료 폴더](2%EC%B0%A8)<br>상세 설명 [상세 설명](docs/versions/stage-2.md)<br>직전 비교·범위 [전체 비교·범위](docs/comparisons/1-to-2.md) |
| **최종/3차** | 자료 폴더·원본 [자료 폴더](%EC%B5%9C%EC%A2%85/3%EC%B0%A8)<br>상세 설명 [상세 설명](docs/versions/stage-3.md)<br>직전 비교·범위 [전체 비교·범위](docs/comparisons/2-to-3.md) |
| **최종/4차** | 자료 폴더·원본 [자료 폴더](%EC%B5%9C%EC%A2%85/4%EC%B0%A8)<br>상세 설명 [상세 설명](docs/versions/stage-4.md)<br>직전 비교·범위 [전체 비교·범위](docs/comparisons/3-to-4.md) |
| **최종/최종** | 자료 폴더·원본 [자료 폴더](%EC%B5%9C%EC%A2%85/%EC%B5%9C%EC%A2%85)<br>상세 설명 [상세 설명](docs/versions/stage-5.md)<br>직전 비교·범위 [전체 비교·범위](docs/comparisons/4-to-final.md) |
| **5차** | 자료 폴더·원본 [자료 폴더](5%EC%B0%A8)<br>상세 설명 [상세 설명](docs/versions/round-5.md)<br>직전 비교·범위 [전체 비교·범위](docs/comparisons/final-to-5.md) |
| **6차** | 자료 폴더·원본 [자료 폴더](6%EC%B0%A8/%EB%B3%80%EA%B2%BD%EC%A0%84_5%EC%B0%A8)<br>상세 설명 [상세 설명](docs/versions/round-6.md)<br>직전 비교·범위 [전체 비교·범위](docs/comparisons/5-to-6-snapshot.md) |
| **7차** | 자료 폴더·원본 [자료 폴더](7%EC%B0%A8)<br>상세 설명 [상세 설명](docs/versions/round-7.md)<br>직전 비교·범위 [전체 비교·범위](docs/comparisons/5-to-7.md) |
| **8차** | 자료 폴더·원본 [자료 폴더](8%EC%B0%A8)<br>상세 설명 [상세 설명](docs/versions/round-8.md)<br>직전 비교·범위 [전체 비교·범위](docs/comparisons/7-to-8.md) |
| **9차** | 자료 폴더·원본 [자료 폴더](9%EC%B0%A8)<br>상세 설명 [상세 설명](docs/versions/round-9.md)<br>직전 비교·범위 [전체 비교·범위](docs/comparisons/8-to-9.md) |
| **10차** | 자료 폴더·원본 [자료 폴더](10%EC%B0%A8)<br>상세 설명 [상세 설명](docs/versions/round-10.md)<br>직전 비교·범위 [전체 비교·범위](docs/comparisons/9-to-10.md) |
| **11차** | 자료 폴더·원본 [자료 폴더](11%EC%B0%A8)<br>상세 설명 [상세 설명](docs/versions/round-11.md)<br>직전 비교·범위 [전체 비교·범위](docs/comparisons/10-to-11.md) |
| **이전 도커 실험** | 자료 폴더·원본 [자료 폴더](%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98)<br>상세 설명 [상세 설명](docs/versions/docker-experiment.md)<br>직전 비교·범위 [전체 비교·범위](docs/comparisons/docker-to-3.md) |
| **최종** | 자료 폴더·원본 [자료 폴더](%EC%B5%9C%EC%A2%85)<br>상세 설명 [상세 설명](docs/versions/final-container.md)<br>직전 비교·범위 [전체 비교·범위](docs/comparisons/final-container.md) |
| **12차** | 자료 폴더·원본 [자료 폴더](12%EC%B0%A8)<br>상세 설명 [상세 설명](docs/versions/round-12.md)<br>직전 비교·범위 [전체 비교·범위](docs/comparisons/11-to-12.md) |
| **13차** | **원본 ID 복구와 실효 계약** · [자료 폴더](13차) · [상세 설명](docs/versions/round-13.md) · [직전 전체 비교](docs/comparisons/12-to-13.md) |
| **14차** | **DMF 문서 무결성 적용** · [자료 폴더](14차) · [상세 설명](docs/versions/round-14.md) · [직전 전체 비교](docs/comparisons/13-to-14.md) |


<a name="️-현재-실험을-보여-주는-10차-대시보드"></a>

<img src="assets/ky/section.svg" width="46" height="5" alt=""/>

## 현재 실험을 보여 주는 10차 대시보드

**다운로드·데이터 준비·GPU 학습·검증·최종 평가의 실제 상태를 입체 모형과 단계별 움직임으로 보여 줍니다.**

영상 탐지·성능 분석·작업 기록은 같은 화면에서 확인합니다. 현재 파일의 진행률과 전체 실험 진행, 관측한 값과 최종 미측정을 구분합니다.

[10차 실행과 화면](10차/README.md) · [화면 검증 범위](10차/design-qa.md) · [공개 변경 기록](10차/변경기록.md) · [9차와 전체 비교](docs/comparisons/9-to-10.md) · [8차 화면과 전체 비교](docs/comparisons/8-to-10.md)

이 화면 변경은 학습 완료나 정밀도·재현율 각각 90% 달성을 뜻하지 않습니다. 시안의 예시 날짜와 수치는 실제 실험값으로 사용하지 않습니다.

<a name="overview"></a>

<a name="‍-제가-구현한-부분"></a>

<img src="assets/ky/section.svg" width="46" height="5" alt=""/>

## 제가 구현한 부분

**쓰레기 객체 탐지 데이터 준비와 학습·평가, 영상 추론 및 실험 결과 정리 코드를 작성했습니다.**

차수별 코드와 지표를 연결해 제가 구현한 내용을 확인할 수 있도록 정리합니다.

<a name="-주요-개발-내용"></a>

<img src="assets/ky/section.svg" width="46" height="5" alt=""/>

## 주요 개발 내용

고정 테스트와 CCTV 해석 한계를 포함한 3차 최종 성능 보고서를 보관합니다.

실험 보고서에 기록된 결과입니다.

- 저장 HTML은 고정 test 150장과 선택한 앙상블·정책의 결과를 보고합니다. 관련 CSV·그림은 보존 산출물입니다.
- 정밀도·재현율 목표 미달과 행위 정답 없는 CCTV의 정확도 미계산을 함께 확인해야 합니다.

**자료별 안내:** [최종](docs/versions/final-container.md) · [1차](docs/versions/stage-1.md) · [2차](docs/versions/stage-2.md) · [최종/3차](docs/versions/stage-3.md) · [최종/4차](docs/versions/stage-4.md) · [최종/최종](docs/versions/stage-5.md) · [전체 기록](docs/VERSIONS.md)

<a name="preview"></a>

<a name="input-processing-output"></a>

<a name="-입력처리출력"></a>

<img src="assets/ky/section.svg" width="46" height="5" alt=""/>

## 입력·처리·출력

| 단계 | 이 프로젝트에서 다루는 내용 |
| :---: | :--- |
| **입력** | 쓰레기 라벨 영상·검사할 동영상 |
| **처리** | YOLO 검출과 IoU 연결, 정지 시간·사람 이탈 조건 |
| **출력** | 검토 후보·결과 영상·CSV·보고서 |


---

<a name="introduction"></a>

<a name="-프로젝트-소개"></a>

<img src="assets/ky/section.svg" width="46" height="5" alt=""/>

## 프로젝트 소개

영상에서 쓰레기 후보를 찾고 사람이 살펴볼 장면을 정리하는 프로젝트입니다.

환경 영상에서 쓰레기 객체를 찾기 위한 데이터 준비·학습·추론 과정을 담았습니다. 초기 노트북과 후속 실험 코드를 보존하고, 클린뷰에서는 영상 업로드·미리보기·작업 상태·결과 확인 흐름을 구성합니다.

| 기능 | 구현 내용 |
| :---: | :--- |
| **데이터 준비** | 쓰레기 탐지 데이터 수집·변환·학습 입력 구성 |
| **모델 학습** | YOLO 기반 학습과 실험 결과 정리 |
| **영상 탐지** | 입력 영상의 프레임을 읽어 모델 추론 수행 |
| **로컬 화면** | 영상 업로드, 미리보기, 작업 시작·상태·로그 확인 |
| **작업 관리** | 작업별 상태 JSON과 로그, 동시 작업 시작 제한 |
| **결과 정리** | 결과 저장과 보고서 생성 코드 |

```mermaid
flowchart LR
    A[쓰레기 탐지 데이터] --> B[데이터 파이프라인]
    B --> C[YOLO 학습]
    C --> D[선택한 가중치]
    E[입력 영상] --> F[영상 검사와 추론]
    D --> F
    F --> G[탐지 결과와 보고서]
    H[로컬 웹 화면] --> I[작업 서버]
    I --> F
    G --> H
```

<a name="repository-structure"></a>

<a name="-저장소-구성"></a>

<img src="assets/ky/section.svg" width="46" height="5" alt=""/>

## 저장소 구성

실험 진입점과 주요 모듈은 다음과 같습니다.

```text
.
├── 1차/illegal_dumping_trash_all_new_datasets.ipynb
├── 2차/illegal_dumping_detector.ipynb
├── 이전 도커 실험/
├── 최종/
│   └── 3차/
│       ├── 데이터/taco/
│       └── 클린뷰/
│           ├── data_pipeline.py
│           ├── train_round3.py
│           ├── detector.py
│           ├── inference.py
│           ├── backend.py
│           ├── launcher.py
│           ├── make_report.py
│           └── requirements-docker.txt
├── docs/VERSIONS.md
└── CHANGELOG.md
```

- [2차 연구 노트북](2차/illegal_dumping_detector.ipynb): 불법투기 탐지 실험의 노트북 진입점.
- [데이터 준비](최종/3차/클린뷰/data_pipeline.py)와 [학습 코드](최종/3차/클린뷰/train_round3.py).
- [영상 프레임 처리·결과 저장](최종/3차/클린뷰/detector.py), [공통 예측·고정 이미지 평가](최종/3차/클린뷰/inference.py), [작업 서버](최종/3차/클린뷰/backend.py), [로컬 실행기](최종/3차/클린뷰/launcher.py).
- [의존성 명세](최종/3차/클린뷰/requirements-docker.txt)와 [버전 기록](docs/VERSIONS.md).

<a name="implementation"></a>

<a name="-주요-기술과-실행-구조"></a>

<img src="assets/ky/section.svg" width="46" height="5" alt=""/>

## 주요 기술과 실행 구조

**영상은 Ultralytics로 객체를 찾고 OpenCV로 프레임을 처리합니다.**

작업 서버는 Linux의 파일 잠금과 프로세스 상태를 사용하며, 로컬 실행기는 Docker 안의 작업 코드와 통신합니다.

`backend.py`의 `TRASH_BASE` 기본값은 `/root/환경 PBL`입니다. 하위 `trash_round3/app`에 상태·업로드·결과 경로를 구성합니다. 로컬 실행기에는 기존 `2026-2` 컨테이너를 전제로 한 처리가 있으므로, 다른 환경에서는 컨테이너 이름·마운트·원격 경로를 함께 확인해야 합니다.

작업 상태와 선택 모델은 파일로 관리합니다. 영상 확장자와 허용 폴더를 확인한 뒤 첫 프레임·FPS·파일 크기 등을 검사하므로, 파일 복사가 끝난 다음 추론을 시작하는 흐름입니다.

<a name="-데이터-분리와-모델-선택"></a>

### 데이터 분리와 모델 선택

`data_pipeline.py`는 기존 사진 정체성과 라벨을 유지하고 검증·테스트 원본의 SHA-256을 대조합니다.

TACO 추가 사진과 pLitterStreet 입력을 수집하며, 기존 URL과 pHash 거리 6 이하의 근접 중복을 제외합니다.

작은 물체 확대 이미지는 학습 사진에서만 만듭니다.

다운로드 코드의 존재와 실제 데이터의 재배포 권한은 구별해야 합니다.

**단계:** 후보 학습

**최종 3차 코드의 설정:** YOLO26x·YOLO26l-P2, mix 각 180 epoch → focus 각 60 epoch

**단계:** 입력과 최적화

**최종 3차 코드의 설정:** 1536 픽셀, batch 2, AdamW, seed 20261013; GPU 메모리 부족 시 batch 1 재시도

**단계:** 고정 평가

**최종 3차 코드의 설정:** 검증 150장·테스트 150장; 평가 시 정확한 장수를 검사

**단계:** 추론 후보

**최종 3차 코드의 설정:** 전체 이미지, 전체+2×2 타일, 전체+3×3 타일; 중복 상자 NMS IoU 0.5

**단계:** 선택 기준

**최종 3차 코드의 설정:** 검증에서 min(정밀도, 재현율), F1, mAP50 순으로 선택

**단계:** 최종 테스트

**최종 3차 코드의 설정:** 선택한 모델·정책·신뢰도를 고정한 뒤 평가; 테스트 뒤 재학습 없음

**단계:** 목표 판정

**최종 3차 코드의 설정:** IoU 0.50에서 정밀도와 재현율 각각 0.90 이상인지 검사


이 표는 실험 설정과 판정 기준입니다. 이전 차수는 축소 입력을, 후속 평가는 원본 해상도를 사용합니다.

<a name="-영상에서-의심-장면을-만드는-조건"></a>

### 영상에서 의심 장면을 만드는 조건

`detector.Events`는 쓰레기 상자를 IoU 0.25초과로 연결하고, 정지 기준 상자와 IoU가 0.55 미만이면 정지 시간을 다시 셉니다.

**기본 설정에서 기존 물체는 초기 10초 이내에 3회 이상 관측되고 기준 위치에서 최소 2초 정지하면 제외됩니다.**

새 물체는 20초 이상 정지하고, 주변에서 한 번 이상 관측한 사람이 마지막으로 보인 뒤 5초 이상 지나야 후보가 됩니다.

최소 3회 관측과 한 번만 알림 조건도 적용합니다.

사람 발 위치와 물체 중심의 화면상 거리를 사용하므로 사람의 소유 관계나 투기 행위 자체를 인식한 결과는 아닙니다.

ROI는 0~1 좌표의 다각형으로 받고, 결과는 `result.mp4`, 프레임별 `frames.csv`, 이벤트·설정의 `summary.json`으로 나뉩니다. `frames.csv`의 `new_candidates`는 해당 프레임에서 새로 생긴 수가 아니라 그 시점까지 누적된 이벤트 수입니다.

영상 중간 디코딩 실패는 완료로 처리하지 않습니다.

<a name="️-실행기와-보조-파일"></a>

### 실행기와 보조 파일

`launcher.py`는 127.0.0.1에만 바인딩하고 매 실행 난수 토큰을 사용합니다. Docker의 기존 `2026-2` 컨테이너로 작업 코드를 복사하며, 영상 업로드는 4GB 이하로 제한합니다. `--self-test`도 컨테이너 초기화와 파일 복사를 수행하므로 단순한 읽기 전용 검사는 아닙니다.

`data_pipeline.py`의 루트는 `/root/환경 PBL/trash_round3`로 고정되어 있습니다. `backend.py`의 `TRASH_BASE` 하나만 바꾸어 전체 프로젝트 경로가 이동하지는 않습니다. `fonts/NanumGothic-Bold.ttf`, 고정 분할 manifest, 데이터·가중치와 선택 모델 파일을 함께 준비해야 합니다.

`build_windows.ps1`은 PyInstaller로 화면·작업 코드·폰트를 묶는 도구입니다. `make_report.py`는 저장된 최종 평가로 그래프·CSV·HTML을 만듭니다. `finalize_round3.py`와 `finish_on_exit.py`는 특정 과거 작업 ID·폴더에 연결된 결과 보관 도구이므로 새 학습을 시작하는 일반 명령으로 사용하지 않습니다.

<a name="-초기-실험과-외부-taco-코드"></a>

### 초기 실험과 외부 TACO 코드

1차 노트북은 YOLOv8m을 150 epoch·입력 960·batch 16으로 설정하고, TACO와 Amsterdam 자료를 출처별 무작위 80/10/10으로 나눕니다.

이 분할은 후속 코드의 중복 그룹 관리와 같지 않습니다.

초기 영상 결과에는 투기 행위 정답 라벨이 없으므로 정지·추적 조건을 만족한 장면은 검토 후보로 해석합니다.

초기 재개 JSON도 모델·영상·설정해시에 결합되어 있지 않습니다.

`데이터/taco/`의 외부 코드는 Pedro F.

Proença와 Matterport 계열의 MIT 라이선스 Mask R-CNN 구현입니다.

TensorFlow 1·Keras 2 기반이며 클린 뷰의 PyTorch·YOLO 학습 코드와 개발 귀속·성능을 구분합니다. `detector.py`는 train/test/evaluate(COCO segmentation) 명령을 제공하고, 세 노트북은 통계·전처리·anchor/ROI 탐색을 다룹니다.

TACO의 `requirements.txt`만으로 TensorFlow·Keras·imgaug·scikit-image·SciPy·pycocotools·h5py가 모두 충족되지는 않습니다.

코드의 최소 버전 검사는 TensorFlow 2·Keras 3 호환성 보증이 아닙니다.

공개 사본에는 클래스 매핑 CSV와 원본 이미지·주석·가중치가 없으므로 해당 외부 예제를 바로 실행할 수 없습니다.

기존 README와 LICENSE를 함께 확인하세요.

<a name="quick-start"></a>

<a name="-빠른-시작"></a>

<img src="assets/ky/section.svg" width="46" height="5" alt=""/>

## 빠른 시작

<a name="-노트북부터-살펴보기"></a>

### 노트북부터 살펴보기

**저장소 루트에서 노트북을 엽니다.**

셀을 실행하기 전 데이터 경로와 다운로드 설정을 확인합니다.

```powershell
python -m pip install jupyterlab
python -m jupyter lab "2차/illegal_dumping_detector.ipynb"
```

<a name="️-클린뷰-실행-환경-준비"></a>

### 클린뷰 실행 환경 준비

1. Docker 컨테이너와 GPU 환경을 준비하고, `launcher.py`의 컨테이너·원격 경로를 확인합니다.
2. 데이터와 모델 가중치를 준비하고, 컨테이너의 `TRASH_BASE` 및 `trash_round3` 디렉터리 구조를 맞춥니다.
3. 컨테이너 안의 Python 환경에 [의존성 명세](최종/3차/클린뷰/requirements-docker.txt)의 패키지를 준비합니다. 기존 CUDA PyTorch를 재사용하도록 작성된 명세이므로 CPU 패키지로 임의 교체하지 않습니다.
4. 필요한 화면 자산과 모델 선택 파일이 준비되어 있는지 확인한 뒤 로컬 실행기를 시작합니다.

```powershell
cd "최종/3차/클린뷰"
python launcher.py --no-browser
```

실행기는 로컬 주소와 접근 토큰을 세션 파일에 기록합니다. 위 명령은 코드에 존재하는 실행 진입점이며, 이 공개 사본만으로 Docker·데이터·모델까지 자동 설치되지는 않습니다.

원본 영상과 학습 가중치는 별도로 준비해야 합니다.

<a name="data-settings"></a>

<a name="-데이터-구성과-실험-설정"></a>

<img src="assets/ky/section.svg" width="46" height="5" alt=""/>

## 데이터 구성과 실험 설정

<a name="-보존한-최종-성능-보고서"></a>

### 보존한 최종 성능 보고서

[3차 최종 보고서](최종/최종/성능보고서/3차_최종보고서.html)와 [최종 성능 CSV](최종/최종/성능보고서/최종성능.csv)를 함께 보관합니다. 다음 수치는 저장된 CSV의 **고정 테스트 150장·검증에서 선택한 신뢰도** 조건을 반올림한 값입니다.

| 지표 | 보존된 결과 |
| :---: | ---: |
| **정밀도** | 61.36% |
| **재현율** | 65.83% |
| **F1** | 63.52% |
| **mAP50** | 67.31% |
| **mAP50–95** | 45.70% |

정밀도·재현율 각각 90% 이상이라는 목표에는 미달했습니다. 보고서의 그래프 5개·집계 CSV와 기존 글꼴·OFL 라이선스를 함께 포함합니다. GitHub에서 HTML은 소스로 표시될 수 있으므로 보고서 폴더를 함께 내려받아 로컬 브라우저로 확인할 수 있습니다.


| 구성 | 역할 |
| :---: | :--- |
| **TACO 관련 코드** | 쓰레기 데이터 다운로드와 탐지 데이터 처리 참고 |
| **노트북 입력 데이터** | 각 실험 셀에서 지정한 탐지 데이터셋 |
| **모델 가중치** | 학습 결과 또는 사용자가 준비한 탐지 모델 |
| **영상 입력** | `.mp4`, `.avi`, `.mov`, `.mkv`, `.m4v` |
| **작업 상태** | 작업별 JSON, 실행 로그, 선택 모델 정보 |
| **결과** | 탐지 결과 영상·파일과 보고서 생성물 |

데이터셋의 다운로드 경로와 이용 조건은 각각 확인해야 합니다. 코드에 포함된 다운로드 도구가 해당 데이터 전체를 저장소에서 배포한다는 뜻은 아닙니다.

객체 탐지와 추적으로 사람이 검토할 쓰레기 후보 장면을 찾습니다. 행동 의도와 법적 위반 여부의 판단에는 별도의 확인이 필요합니다. 성능 비교에는 같은 데이터 분할·모델·추론 조건을 사용합니다.

<a name="troubleshooting"></a>

<a name="️-문제-해결"></a>

<img src="assets/ky/section.svg" width="46" height="5" alt=""/>

## 문제 해결

| 증상 | 확인할 내용 |
| :--- | :--- |
| **Docker 또는 컨테이너 오류** | Docker 실행 여부, `launcher.py`의 컨테이너 이름과 경로 |
| **모델을 찾지 못함** | 가중치 파일 위치와 선택 모델 정보 |
| **영상 미리 보기가 실패함** | 복사 완료 여부, 0바이트 파일, 코덱, 첫 프레임·FPS |
| **새 작업이 시작되지 않음** | 진행 중인 작업과 작업별 상태·로그 |
| **Linux 파일 잠금 오류** | `backend.py`를 Linux 컨테이너 환경에서 실행했는지 확인 |
| **로컬 화면 접근 오류** | 실행기가 생성한 현재 세션 URL과 접근 토큰 |

---

<div align="center">

**데이터 준비 → 학습 → 영상 탐지 → 결과 확인**

</div>

<img src="assets/ky/section.svg" width="46" height="5" alt=""/>

## 2026-10-30 실행·추가 학습 자료

[D 드라이브 대시보드와 5차 코드](5차/README.md)에 실행 조건과 학습 후 오류 진단을 정리했습니다. 최종 성능 평가는 별도로 확인해야 합니다.

<img src="assets/ky/section.svg" width="46" height="5" alt=""/>

## 7차 대규모 자료 추가 학습

[7차 코드와 실행 조건](7차/README.md)에 원본 보존·출처 균형·분할 평가·독립 작업을 정리했습니다. 2026-10-30 자료 수신 및 자동 준비 작업을 시작했으며, 장기 학습 완료와 90% 달성은 아직 확인되지 않았습니다.


[주석·공백·문서·보고서를 포함한 전체 공개 파일 비교 →](docs/FOLDER_COMPARISONS.md)


[주석·공백·문서·보고서를 포함한 전체 공개 파일 비교 →](docs/FOLDER_COMPARISONS.md)


<a name="️-11차-수신-복구"></a>

<img src="assets/ky/section.svg" width="46" height="5" alt=""/>

## 11차수신 복구

[복구 도구](11차/README.md) · [공개 변경 기록](docs/changes/2026-11-02-11차복구.md) · [10차와 비교](docs/comparisons/10-to-11.md)

**실행 범위:** 원래 7차 동결 설치 환경을 대상으로 합니다.

공개 저장소만 복제하면 16개 원본 기준 검사에 실패할 수 있습니다.

공개 사본에는 원래 `docs/구현계획.md`, `docs/설계.md` 두 문서가 없고 `tests/test_worker.py`는 원본 CRLF와 공개 LF의 바이트가 다릅니다.

원래 기준 파일이 필요하며 기준 해시를 새 값으로 갱신해 우회하지 않습니다.

현재 로컬 설치에서 기준 16개가 맞는 것과 공개 복제 본의 완전성을 구분합니다.

<a name="-12차-실험-보고서-도구"></a>

<img src="assets/ky/section.svg" width="46" height="5" alt=""/>

## 12차 실험 보고서 도구

[보고서 생성 도구](12차/README.md) · [공개 변경 기록](docs/changes/2026-11-02-12차보고서도구.md) · [11차와 비교](docs/comparisons/11-to-12.md)

**지정된 실험이 끝난 뒤 동결 결과를 확인하고 Word와 같은 원고 PDF를 만드는 후처리 도구입니다.**

실제 성능·목표 달성은 실험의 측정 결과로 판정하며, 공개된 고정 본문은 실제 최종 보고서가 아닙니다.

기존 7차 동결 설치 환경이 필요합니다. 공개 저장소에는 기준 문서 두 개가 없고 검사 파일 하나의 줄 바꿈 바이트가 달라 단독 복제 본만으로 원본 해시 검사를 통과하지 못할 수 있습니다.

기준 해시를 현재 값으로 바꾸어 우회하지 않으며, 10차 안전 읽기와 글꼴 및 11차 복구 코드의 고정 의존성도 확인합니다.

<a name="-최종-배포-사용안내"></a>

<img src="assets/ky/section.svg" width="46" height="5" alt=""/>

## 최종 배포 사용안내

기존 최종 보고서와 함께 [사용안내 원문](최종/최종/사용안내.txt)을 확인할 수 있습니다.

Docker 환경·클린뷰 실행·결과 위치를 안내하는 기존 문서이며, [문서 추가 기록](docs/changes/2026-11-02-배포사용안내.md)과 [이번 전체 텍스트 비교](docs/comparisons/2026-11-02-deployment-guide.patch)를 함께 연결합니다.

제품의 새 개발 차수나 새 실험 결과를 추가한 것은 아닙니다.

<img src="assets/ky/section.svg" width="46" height="5" alt=""/>

## ICT 안전 수업의 DMF 적용

문서별 변경 제한과 버전·감사 기록을 실제 DMF 라이브러리로 검사합니다. 기존 학습과 분리된 로컬 검증이며 Official 승격은 수행하지 않습니다. [14차 실행과 범위](14차/README.md) · [직전 차수와 전체 비교](docs/comparisons/13-to-14.md)

[ICT 안전 프로젝트 DMF 적용 보고서 PDF](14차/보고서/ICT%20안전%20프로젝트%20DMF%20적용%20보고서.pdf) · [편집 가능한 Word](14차/보고서/ICT%20안전%20프로젝트%20DMF%20적용%20보고서.docx)
