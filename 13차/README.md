<!-- ky-reader:start -->
<p align="center"><a href="../README.md"><img src="../assets/ky/mark.svg" alt="Home" width="24"/></a> &nbsp; <a href="README.md">한국어</a> &nbsp; · &nbsp; <a href="../en/README.md">English overview</a> &nbsp; · &nbsp; <a href="https://puvkid.github.io/PUVKID/?lang=ko#project=Illegal-Dumping-Detection-Project&amp;view=doc&amp;file=13%EC%B0%A8%2FREADME.md"><strong>웹에서 보기 ↗</strong></a></p>
<p align="center"><a href="../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A81.md"><img src="../assets/ky/l1.svg" alt="Level 1 · Beginner" width="16%"/></a> <a href="../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A82.md"><img src="../assets/ky/l2.svg" alt="Level 2 · Explorer" width="16%"/></a> <a href="../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A83.md"><img src="../assets/ky/l3.svg" alt="Level 3 · Practitioner" width="16%"/></a> <a href="../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A84.md"><img src="../assets/ky/l4.svg" alt="Level 4 · Advanced" width="16%"/></a> <a href="../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A85.md"><img src="../assets/ky/l5.svg" alt="Level 5 · Expert" width="16%"/></a></p>
<p align="center"><img src="../assets/ky/rule.svg" alt="" width="560"/></p>
<!-- ky-reader:end -->

# 🧩 13차 — 마지막 실험의 원본 ID 복구

원자료 수신 뒤 보존 pLitter 파일명을 해석하지 못해 종료된 같은 실험을 이어가는 복구 도구입니다. 기존 `plitter_<ID>.jpg`를 엄격하게 해석하고, 같은 공식 주석과 보존 생성 코드에 근거해 과거 사용 ID를 복원합니다. 새 데이터·후보 실험·테스트 튜닝을 추가하지 않습니다.

<img src="../assets/ky/section.svg" width="46" height="5" alt=""/>

## 🔬 무엇이 달라졌는가

7차 원본과 준비 계약을 보존하고 `effective_prepare.py`에 네 AST 변화만 둡니다.

원래 7차의 정규화·누출 방지·분할·학습·평가를 유지합니다.

원본 준비 SHA만으로 실효 전체를 검증했다고 쓰지 않고, 13차 제품 canonical과 resolver·공식 입력·ID 대응·작업 계보·준비 manifest를 함께 묶습니다.

공식 주석의 ID 대응은 과거 1,999개와 5차 3,839개, 중복 642개, 합집합 5,196개입니다. 과거 JPEG는 재인코딩 및 최대 2,048 축소 결과이므로 새 공식 원본과 해시가 같다고 주장하지 않습니다.

<img src="../assets/ky/section.svg" width="46" height="5" alt=""/>

## ⚙️ 실행 경계

**실제 실행은 기존 Docker Linux와 7차 작업자의 시작·실행 잠금 및 작업 저장소를 사용합니다.**

이전 실패 작업은 보존하고 새 시도에 `resume_of`를 기록합니다. 10차 대시보드의 디자인과 읽기 경로는 바꾸지 않습니다.

GPU 학습은 같은 두 후보의 최대 60·45 epoch 및 각각 6시간 예산으로 이어집니다.

실제 정밀도·재현율 90%를 보장하지 않습니다.

`recovery.py --start`와 `--worker`는 비공개 계획과 독립 검증에서 동결한 `--expected-canonical`이 모두 있어야 합니다.

조회나 보고서 생성은 학습을 시작하지 않습니다.

소스 캐시가 없거나 달라지면 원인을 확인해야 하며 이 복구에서 새 자료를 받지 않습니다.

기존 모델이나 다른 GPU 작업을 중단하지 않습니다.

<img src="../assets/ky/section.svg" width="46" height="5" alt=""/>

## 📄 보고서

정상 완료 후 세 고정 테스트와 선택 가중치 및 실효 복구 계약을 대조한 다음 Word와 같은 원고 PDF 두 파일만 새 최종 하위 폴더에 저장합니다.

앞선 미완료 보고서는 보존합니다. [보고서 연결](docs/보고서.md), [설계](docs/설계.md), [변경 기록](변경기록.md)을 확인할 수 있습니다.

<img src="../assets/ky/section.svg" width="46" height="5" alt=""/>

## ✅ 검증

13차 실제 root에서 `python -B -X utf8 -m unittest discover -s tests -v` 및 `python -B -X utf8 verify_sources.py`를 실행합니다.

소스 동결 후에는 `verify_sources.py --expected-canonical <동결SHA256>`도 대조합니다. canonical은 외부 검토 기록에서 주어지며 현재 값으로 원본 baseline을 교체하지 않습니다.

단위 검사 성공은 실제 GPU 학습 완료가 아닙니다.

7차·12차의 로컬 원본과 보존 데이터가 필요한 연결 도구입니다. 공개 코드만 복제한 환경에는 대용량 원본·모델·비공개 계획이 포함되지 않으며 실제 기동을 보장하지 않습니다.

<img src="../assets/ky/section.svg" width="46" height="5" alt=""/>

## 📚 자료 근거

[pLitterStreet 공식 자료](https://zenodo.org/records/8288500), [PlastOPol 공식 자료](https://zenodo.org/records/5829156), [UAVVaste 공식 자료](https://zenodo.org/records/8214061)를 사용한 기존 계획을 유지합니다.

원자료 권리와 평가 한계는 [7차 고정 계약](../7차/docs/출처와실험계약.md)을 따릅니다.

원본 데이터나 모델을 이 복구 코드와 함께 재배포하지 않습니다.
