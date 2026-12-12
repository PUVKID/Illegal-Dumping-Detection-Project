<!-- ky-reader:start -->
<p align="center"><a href="../README.md"><img src="../assets/ky/mark.svg" alt="Home" width="24"/></a> &nbsp; <a href="VERSIONS.md">한국어</a> &nbsp; · &nbsp; <a href="../en/README.md">English overview</a> &nbsp; · &nbsp; <a href="https://puvkid.github.io/PUVKID/?lang=ko#project=Illegal-Dumping-Detection-Project&amp;view=doc&amp;file=docs%2FVERSIONS.md"><strong>웹에서 보기 ↗</strong></a></p>
<p align="center"><a href="%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A81.md"><img src="../assets/ky/l1.svg" alt="Level 1 · Beginner" width="16%"/></a> <a href="%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A82.md"><img src="../assets/ky/l2.svg" alt="Level 2 · Explorer" width="16%"/></a> <a href="%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A83.md"><img src="../assets/ky/l3.svg" alt="Level 3 · Practitioner" width="16%"/></a> <a href="%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A84.md"><img src="../assets/ky/l4.svg" alt="Level 4 · Advanced" width="16%"/></a> <a href="%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A85.md"><img src="../assets/ky/l5.svg" alt="Level 5 · Expert" width="16%"/></a></p>
<p align="center"><img src="../assets/ky/rule.svg" alt="" width="560"/></p>
<!-- ky-reader:end -->

<a name="️-현재-공개-자료와-차수별-변화"></a>

# 현재 공개 자료와 차수별 변화

| 차수·위치 | 현재 파일 | 전체 비교 |
| :---: | ---: | :--- |
| **[1차](../1%EC%B0%A8)** | 1 | [비교](folder-comparisons/step-1.md) |
| **[2차](../2%EC%B0%A8)** | 1 | [비교](folder-comparisons/step-2.md) |
| **[최종/3차](../%EC%B5%9C%EC%A2%85/3%EC%B0%A8)** | 62 | [비교](folder-comparisons/step-3.md) |
| **[최종/4차](../%EC%B5%9C%EC%A2%85/4%EC%B0%A8)** | 4 | [비교](folder-comparisons/step-4.md) |
| **[최종/최종](../%EC%B5%9C%EC%A2%85/%EC%B5%9C%EC%A2%85)** | 10 | [비교](folder-comparisons/step-5.md) |
| **[5차](../5%EC%B0%A8)** | 23 | [비교](folder-comparisons/step-6.md) |
| **[6차](../6%EC%B0%A8)** | 5 | [비교](folder-comparisons/step-7.md) |
| **[7차](../7%EC%B0%A8)** | 15 | [비교](folder-comparisons/step-8.md) |
| **[8차](../8%EC%B0%A8)** | 17 | [비교](folder-comparisons/step-9.md) |
| **[9차](../9차/)** | 2 | [비교](comparisons/8-to-9.md) |
| **[10차](../10차/)** | 38 | [9차와 비교](comparisons/9-to-10.md) · [8차 화면과 비교](comparisons/8-to-10.md) |
| **[11차](../11차/)** | 7 | [비교](comparisons/10-to-11.md) |
| **[12차](../12차/)** | 19 | [비교](comparisons/11-to-12.md) |
| **[이전 도커 실험](../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98)** | 53 | [비교](folder-comparisons/step-10.md) |

현재 수량은 각 보존 폴더의 전체 공개 파일을 셉니다. 별도 자료 묶음 사이의 같은 파일도 각 경로에서 보존합니다.

<a name="-자료별-의미와-근거"></a>

<img src="../assets/ky/section.svg" width="46" height="5" alt=""/>

## 자료별 의미와 근거

| 자료 | 실제 경로 | 목적과 내용 | 근거 |
| :---: | :--- | :--- | :---: |
| **[1차](versions/stage-1.md)** | `1차` | 여러 쓰레기 자료를 한 클래스로 통합해 YOLOv8m을 학습하고 영상 후보를 추적합니다. | [자료](../1%EC%B0%A8/illegal_dumping_trash_all_new_datasets.ipynb) |
| **[2차](versions/stage-2.md)** | `2차` | 봉투·낱개 쓰레기 분류와 배경 변화·사람 체류를 결합하는 노트북입니다. | [자료](../2%EC%B0%A8/illegal_dumping_detector.ipynb) |
| **[최종/3차](versions/stage-3.md)** | `최종/3차` | 데이터 준비, 검증 선택, 고정 테스트, 클린뷰 영상 실행을 분리합니다. | [자료](../%EC%B5%9C%EC%A2%85/3%EC%B0%A8/%ED%81%B4%EB%A6%B0%EB%B7%B0/train_round3.py) |
| **[최종/4차](versions/stage-4.md)** | `최종/4차` | 최종 앙상블의 단일 프레임 표시와 문서 PDF 렌더 작업을 보관합니다. | [자료](../%EC%B5%9C%EC%A2%85/4%EC%B0%A8/_%EC%9E%91%EC%97%85/make_frame.py) |
| **[최종/최종](versions/stage-5.md)** | `최종/최종` | 고정 테스트와 CCTV 해석 한계를 포함한 3차 최종 성능 보고서를 보관합니다. | [자료](../%EC%B5%9C%EC%A2%85/%EC%B5%9C%EC%A2%85/%EC%84%B1%EB%8A%A5%EB%B3%B4%EA%B3%A0%EC%84%9C/3%EC%B0%A8_%EC%B5%9C%EC%A2%85%EB%B3%B4%EA%B3%A0%EC%84%9C.html) |

연구 자료와 관련 코드를 경로별로 정리했습니다.

`최종`은 `최종/3차`, `최종/4차`, `최종/최종`을 포함하는 상위 경로입니다. 하위 항목을 상위 항목과 나란한 독립 차수로 합산하지 않습니다.

<a name="️-자료별-기능-비교"></a>

<img src="../assets/ky/section.svg" width="46" height="5" alt=""/>

## 자료별 기능 비교

| 경로 | 확인한 역할 |
| :---: | :--- |
| `1차` | 쓰레기 데이터셋 통합·1개 클래스 YOLOv8m 재학습과 영상 평가 노트북 |
| `2차` | 봉투와 낱개 쓰레기 분류를 위한 YOLOv8n 학습 및 영상 처리 노트북 |
| `최종/3차` | 중복 관리 데이터 준비, 학습·검증 선택·고정 테스트와 클린뷰 추론 코드 |
| `최종/4차` | 프레임 구성·문서 렌더 작업 코드 |
| `최종/최종` | 3차 최종 성능 보고서와 저장된 그림·CSV |

3차의 [데이터 준비](../최종/3차/클린뷰/data_pipeline.py), [학습](../최종/3차/클린뷰/train_round3.py), [추론](../최종/3차/클린뷰/inference.py)을 각각 확인할 수 있습니다. 4차에는 3차 모델의 설명 이미지와 문서 변환 도구를 구성했습니다.


<a name="-연구개발-자료"></a>

<img src="../assets/ky/section.svg" width="46" height="5" alt=""/>

## 연구·개발 자료

**자료와 안내:** [최종](versions/final-container.md)

**자료의 성격:** 상위 보관 경로

**구체적인 차이와 연결:** 하위 3차·4차·최종을 포함하는 컨테이너입니다. 파일 수 표의 최종 52개와 하위 파일을 중복 합산하지 않습니다.

**자료와 안내:** [1차](versions/stage-1.md)

**자료의 성격:** 객체 탐지 학습

**구체적인 차이와 연결:** 쓰레기 한 클래스 탐지가 중심입니다. 2차의 봉투/낱개 구분 및 사람 체류 기반 절차와 구분합니다.

**자료와 안내:** [2차](versions/stage-2.md)

**자료의 성격:** 영상 사건 후보 처리

**구체적인 차이와 연결:** 학습 모델만 교체한 판이 아니라 영상 사건 후보의 구성 방식이 달라집니다. 가까운 사람과 물체를 연결하는 휴리스틱을 행위 정답으로 보지 않습니다.

**자료와 안내:** [최종/3차](versions/stage-3.md)

**자료의 성격:** 모듈화된 학습·앱

**구체적인 차이와 연결:** 1·2차 단일 노트북에서 데이터·학습·추론·화면을 파일별로 분리한 단계입니다. 검증으로 선택한 정책과 고정 시험 결과의 역할을 구분합니다.

**자료와 안내:** [최종/4차](versions/stage-4.md)

**자료의 성격:** 보고서·프레임 작업

**구체적인 차이와 연결:** 3차 모델의 단일 프레임 결과와 문서를 정리했습니다.

**자료와 안내:** [최종/최종](versions/stage-5.md)

**자료의 성격:** 성능보고서 보관

**구체적인 차이와 연결:** 3차 성능 보고서를 최종 위치에 정리했습니다.


각 안내에는 해당 주장의 파일·함수·노트북 셀 또는 원고 쪽수를 연결했습니다. 위 파일 수 표의 경로 비교와 이 표의 의미 비교는 집계 단위가 다릅니다.

<img src="../assets/ky/section.svg" width="46" height="5" alt=""/>

## 8차

[원래 클린뷰 복원](versions/round-8.md)과 [직전7차 전체 비교](comparisons/7-to-8.md)를 추가합니다. 7차 학습은 보존하며 새 화면에서 현재 상태를 읽습니다.

<img src="../assets/ky/section.svg" width="46" height="5" alt=""/>

## 10차

[입체 실험 대시보드](versions/round-10.md)는 현재 작업의 다섯 단계와 상태를 실제 WebGL 모형·문구·색상으로 연결합니다. [9차 운영 기록과 전체 비교](comparisons/9-to-10.md), [8차 화면과 전체 비교](comparisons/8-to-10.md), [변경 기록](../10차/변경기록.md), [화면 검증](../10차/design-qa.md)을 함께 확인할 수 있습니다. 7차 학습·8차 원본을 보존하며 최종 성능은 별도 평가가 필요합니다.

<img src="../assets/ky/section.svg" width="46" height="5" alt=""/>

## 13차와 14차

| 차수 | 범위 | 자료 |
| :---: | :--- | :---: |
| **13차** | 원본 ID 복구와 실효 실행 계약 | [상세](versions/round-13.md) · [직전 비교](comparisons/12-to-13.md) |
| **14차** | DMF 문서 무결성 로컬 검증 | [상세](versions/round-14.md) · [직전 비교](comparisons/13-to-14.md) |
