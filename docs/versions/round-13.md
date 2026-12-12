<!-- ky-reader:start -->
<p align="center"><a href="../../README.md"><img src="../../assets/ky/mark.svg" alt="Home" width="24"/></a> &nbsp; <a href="round-13.md">한국어</a> &nbsp; · &nbsp; <a href="../../en/README.md">English overview</a> &nbsp; · &nbsp; <a href="https://puvkid.github.io/PUVKID/?lang=ko#project=Illegal-Dumping-Detection-Project&amp;view=doc&amp;file=docs%2Fversions%2Fround-13.md"><strong>웹에서 보기 ↗</strong></a></p>
<p align="center"><a href="#reading-level-1"><img src="../../assets/ky/l1.svg" alt="Level 1 · Beginner" width="16%"/></a> <a href="#reading-level-2"><img src="../../assets/ky/l2.svg" alt="Level 2 · Explorer" width="16%"/></a> <a href="#reading-level-3"><img src="../../assets/ky/l3.svg" alt="Level 3 · Practitioner" width="16%"/></a> <a href="#reading-level-4"><img src="../../assets/ky/l4.svg" alt="Level 4 · Advanced" width="16%"/></a> <a href="#reading-level-5"><img src="../../assets/ky/l5.svg" alt="Level 5 · Expert" width="16%"/></a></p>
<p align="center"><img src="../../assets/ky/rule.svg" alt="" width="560"/></p>
<!-- ky-reader:end -->

# 13차 원본 ID 복구와 실효 실행 계약

[LEVEL 1 - Beginner](#user-content-reading-level-1) · [LEVEL 2 - Explorer](#user-content-reading-level-2) · [LEVEL 3 - Practitioner](#user-content-reading-level-3) · [LEVEL 4 - Advanced](#user-content-reading-level-4) · [LEVEL 5 - Expert](#user-content-reading-level-5)

<details open>
<summary><strong>LEVEL 1 · Beginner — 목적과 동작부터</strong></summary>

<a id="reading-level-1"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## LEVEL 1 - Beginner

사진을 준비하다가 멈춘 원인은 과거에 저장한 사진 이름과 다음 준비 코드가 알아보는 이름이 달랐기 때문입니다.

예를 들어 `plitter_47668.jpg`의 47668을 공식 주석의 사진 ID와 대조합니다.

경로에 우연히 들어 있는 숫자를 사진 번호로 추측하지 않습니다.

13차는 같은 실험을 이어 갈 수 있게 연결하는 복구 도구이며 새 모델 성능을 측정한 결과가 아닙니다.

| 확인할 일 | 쉬운 예시와 동작 | 남는 자료 |
| :---: | :--- | :--- |
| **사진 번호 찾기** | 마지막 파일명 전체가 plitter 또는 street 접두사·양의 정수·jpg 형식이어야 함 | 공식 ID 대응표 |
| **잘못된 이름 막기** | 0·앞자리 0·jpg.bak·모르는 ID·같은 번호 중복은 거부 | 실패 원인 보존 |
| **원래 동작 지키기** | 복사한 준비 코드의 위치·가져오기·번호 해석·원본 해시 표시 네 곳만 변경 | 원본 계약과 별도 복구 계약 |
| **준비 전후 나누기** | 먼저 코드와 자료를 고정하고, 실제 준비 뒤 파일 목록을 다시 고정 | recovery13.json·prepared.json |
| **같은 작업 이어 가기** | 한 작업만 실행하고 이전 실패와 새 시도를 resume_of로 연결 | 잠금과 작업 이력 |
| **보고서 만들기** | 정상 종료와 선택 가중치·세 고정 테스트·복구 계약 확인 뒤 생성 | 같은 원고 Word·PDF 두 파일 |

대응을 확인한 ID는 과거 1,999개, 5차 3,839개이며 겹치는 642개를 한 번만 세면 합집합 5,196개입니다. 이는 새 학습 성능이나 새 사진 다운로드 수가 아닙니다.

과거 사진은 다시 JPEG로 저장하고 최대 2,048로 줄인 것이어서 새 공식 원본과 바이트가 같다는 뜻도 아닙니다.

먼저 기존 7차 설치와 보존 사진·공식 주석·완성된 캐시가 있는지 확인한 뒤 아래 공통 검증 안내를 따릅니다.

공개 코드만 내려 받으면 원본과 모델·비공개 실행 계획이 없어 그대로 시작할 수 없습니다. 7차 기준 16 파일은 11개 일치·2개 부재·3개 상이하므로 기준 해시를 새 값으로 바꾸면 안 됩니다.

조회와 보고서 확인은 학습을 시작하지 않습니다.

실제 시작에는 비공개 계획과 독립 검토에서 고정한 expected-canonical이 필요하며 현재 중단한 학습을 이 문서를 보고 재개하지 않습니다.

Windows 검사는 43개를 모았고 Linux 전용 1개는 건너뛰었습니다.

Docker에서는 43개를 통과한 기록이 있습니다.

번호의 모호함·파일 변조·중복 시작·보고서 연결을 검사한 결과이며 실제 GPU 학습이 끝났다는 뜻은 아닙니다.

원래 두 후보의 최대 60·45 epoch와 각각 6시간 계획을 유지하고, 정밀도·재현율 90% 달성은 보장하지 않습니다.

보고서 연결 시험은 합성 자료였으며 실제 개인 최종 보고서를 공개한 것도 아닙니다. 14차의 DMF 문서 롤백 기능과 이 복구 기능은 구분합니다.

### 현재 공개 사본의 원본 대조

불변 Git blob과 original-baseline의 실제 대조에서 7차 기준 16 파일은 11개 일치·2개 부재·3개 상이입니다.

없는 파일은 docs/구현계획.md와 docs/설계.md이며, 다른 파일은 docs/이전검증분석.md·docs/출처와실험계약.md·tests/test_worker.py입니다.

상 이 파일을 모두 개 행 차이로 단정하지 않습니다. 10·12차 의존성을 포함한 전체 original-baseline 21 파일은 16개 일치·2개 부재·3개 상이입니다.

아래 보존 전문이나 과거 설명의 “16 중 13”은 이전의 불충분한 대조이며 현재 판정에는 이 재대조를 적용합니다.

원본 baseline과 과거 원문을 고쳐 결과를 맞추지 않습니다.

### 검증과 원문 연결

보존된 13차 설치 폴더를 cwd로 사용해 `python -B -X utf8 -m unittest discover -s tests -v`와 `python -B -X utf8 verify_sources.py`를 실행합니다.

독립 검토에서 별도 보존한 SHA가 있을 때 `verify_sources.py --expected-canonical`의 값으로 지정합니다.

현재 값을 새 원본 기준으로 쓰지 않습니다.

이 문서 편집에서 검사를 새로 실행한 것으로 쓰지 않으며 위 숫자는 보존 검증 기록입니다.

[요구사항](../../13차/docs/요구사항.md) · [설계](../../13차/docs/설계.md) · [보고서 연결과 미완료 조건](../../13차/docs/보고서.md) · [준비 코드 전체 차이](../comparisons/7-to-13-prepare.patch)


[같은 수준의 프로젝트 안내](../읽기안내/레벨1.md) · [자료 폴더](../../13차) · [전체 비교](../comparisons/12-to-13.md)

[이전 차수의 같은 수준 설명](round-12.md#user-content-reading-level-1) · [다음 차수의 같은 수준 설명](round-14.md#user-content-reading-level-1)


</details>

<details>
<summary><strong>LEVEL 2 · Explorer — 구성과 연결 원리</strong></summary>

<a id="reading-level-2"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## LEVEL 2 - Explorer

복구의 핵심은 파일명에서 얻은 ID와 공식 주석의 ID를 연결하고, 그 연결에 사용한 코드까지 고정하는 것입니다.

과거 생성기는 plitter 접두사를 사용했고 다음 준비 코드는 street 접두사를 찾았습니다.

새 해석기는 경로의 마지막 이름만 완전 매칭하므로 부모 폴더 숫자나 확장자 뒤 글자를 오인하지 않습니다. plitter와 street의 양의 정수 ID만 허용하며 선행 0·중복·공식 주석 간 불일치·모르는 ID는 거부합니다.

| 연결 단계 | 앞 단계에서 받는 것 | 다음 단계에 주는 근거 |
| :---: | :--- | :--- |
| **공식 대응** | 보존 파일명·과거 생성 코드·동일 공식 주석 | 과거 1,999·5차 3,839·중복 642·합집합 5,196 ID |
| **정적 파생** | 보존 7차 준비 코드 | import·ROOT·ID 호출·원본 SHA 표현 네 변화만 있는 실효 코드 |
| **시작 전 동결** | 실효 코드·resolver·공식 입력·캐시·이전 작업 | source_frozen과 복구 계약 |
| **준비 후 동결** | 실제 data_manifest와 원래 준비 계약 | 별도 prepared.json과 prepared 상태 |
| **실행 연결** | 같은 두 후보 계획·원래 worker | 잠금으로 단일 실행, 실패와 resume_of 계보 |
| **보고서 연결** | 정상 완료·선택 가중치·고정 테스트 | 기본 검증 뒤 복구 검증을 더한 Word·PDF |

원래 preparation_sha256은 7차 코드의해 시로 남기고, 실제 실행한 파생 코드와 ID 해석기는 recovery13 계약에 따로 담습니다.

준비 전에는 아직 없는 최종 manifest를 고정했다고 주장하지 않고 실제 준비가 끝나면 두 번째 기록으로 결합합니다.

보고서 연결도 12차 기본 검증을 생략하지 않고 validate_recovery로 코드·입력·계보·준비 manifest를 더 확인합니다.

실패·진행 중 작업은 정상 최종 문서로 만들지 않습니다.

ID 합집합은 공식 대응의 집계입니다.

재인코딩·최대 2,048 축소된 과거 JPEG와 새 원본의 SHA가 같다는 주장이 아닙니다.

완성된 캐시를 크기·MD5·SHA로 확인해 재사용하며 없거나 바뀐 경우 새 다운로드로 우회하지 않습니다.

원래 분할·정규화·검증·테스트 조건과 두 후보의 최대 60·45 epoch, 후보당 6시간을 유지합니다.

조회와 보고서 생성은 학습 기동과 별개이고 시작에는 고정 canonical과 비공개 계획이 필요합니다.

기존 설치에서 아래 공통 검증 명령을 사용합니다.

기록된 검사는 Windows 43개 중 Linux 전용 1개 건너뜀, Docker 43개 통과이며 ID·해시·잠금·계보·보고서의 제어 사례를 확인했습니다.

이것은 GPU 완료나 90% 성능 보장이 아닙니다.

공개 본은 7차 기준 16 파일 중 11개 일치·2개 부재·3개 상이와 대용량 자료·모델·비공개 계획 부재 때문에 완전한 실행 환경이 아닙니다.

원래 baseline을 현재 해시로 바꾸지 않습니다.

로컬 계약은 외부 신원 인증이 아니며 13차에 DMF 병합·롤백을 구현한 것으로 해석하지 않습니다.

### 현재 공개 사본의 원본 대조

불변 Git blob과 original-baseline의 실제 대조에서 7차 기준 16 파일은 11개 일치·2개 부재·3개 상이입니다.

없는 파일은 docs/구현계획.md와 docs/설계.md이며, 다른 파일은 docs/이전검증분석.md·docs/출처와실험계약.md·tests/test_worker.py입니다.

상 이 파일을 모두 개 행 차이로 단정하지 않습니다. 10·12차 의존성을 포함한 전체 original-baseline 21 파일은 16개 일치·2개 부재·3개 상이입니다.

아래 보존 전문이나 과거 설명의 “16 중 13”은 이전의 불충분한 대조이며 현재 판정에는 이 재대조를 적용합니다.

원본 baseline과 과거 원문을 고쳐 결과를 맞추지 않습니다.

### 검증과 원문 연결

보존된 13차 설치 폴더를 cwd로 사용해 `python -B -X utf8 -m unittest discover -s tests -v`와 `python -B -X utf8 verify_sources.py`를 실행합니다.

독립 검토에서 별도 보존한 SHA가 있을 때 `verify_sources.py --expected-canonical`의 값으로 지정합니다.

현재 값을 새 원본 기준으로 쓰지 않습니다.

이 문서 편집에서 검사를 새로 실행한 것으로 쓰지 않으며 위 숫자는 보존 검증 기록입니다.

[요구사항](../../13차/docs/요구사항.md) · [설계](../../13차/docs/설계.md) · [보고서 연결과 미완료 조건](../../13차/docs/보고서.md) · [준비 코드 전체 차이](../comparisons/7-to-13-prepare.patch)


[같은 수준의 프로젝트 안내](../읽기안내/레벨2.md) · [자료 폴더](../../13차) · [전체 비교](../comparisons/12-to-13.md)

[이전 차수의 같은 수준 설명](round-12.md#user-content-reading-level-2) · [다음 차수의 같은 수준 설명](round-14.md#user-content-reading-level-2)


</details>

<details>
<summary><strong>LEVEL 3 · Practitioner — 준비·실행·결과 확인</strong></summary>

<a id="reading-level-3"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## LEVEL 3 - Practitioner

재현에는 기존 7차 동결 설치와 보존된 공식 입력·완성 캐시·모델이 필요합니다.

공개 저장소 단독 복제 본은 7차 원본 기준 16 파일 중 11개가 일치하고 두 개가 없으며 세 개는 바이트가 다릅니다.

검사 실패를 기준 해시 교체로 우회하지 말고 필요한 보존 원본을 먼저 확인합니다.

아래 검증 명령은 읽기 검사이며 실제 재개를 지시하는 명령은 아닙니다.

| 순서 | 사용자 확인과 처리 | 성공 조건·거부 시 대응 |
| :---: | :--- | :--- |
| 1.<br>소스 확인 | 원본 baseline과 13차 전체 canonical 대조 | import·ROOT·ID 호출·원본 SHA 표현 네 변화 외 차이 거부 |
| 2.<br>입력 확인 | plitter/street 양의 정수 jpg 전체 이름과 공식 주석 대조 | 선행 0·중복·미확인·출처 불일치 거부, 추정 보정 금지 |
| 3.<br>시작 전 | 비공개 재개 계획·외부 동결 expected-canonical 준비 | 원래 worker만 지정, start.lock/run.lock 중복 실행 거부 |
| 4.<br>준비 | 같은 캐시 검증 후 실효 prepare 실행 | 새 수신 없이 source_frozen에서 prepared.json으로 연결 |
| 5.<br>결과 확인 | 이전 failed 기록·resume_of·새 작업과 final 대응 | 원본·실효 계약과 manifest SHA 모두 일치 |
| 6.<br>보고서 | 12차 기본 검증 다음 validate_recovery 수행 | Word·동일 원고 PDF 두 파일만 새 폴더, 기존 미완료 본 보존 |

공식 대응의 기준 집계는 과거 1,999·5차 3,839·교집합 642·합집합 5,196 ID입니다.

이는 표본별 바이트 동일성의 증거가 아닙니다.

과거 JPEG는 재인코딩되고 최대 2,048 축소됐으므로 과거 SHA와 새 원본 SHA를 구분합니다.

원래 준비 계약에는 원본 코드 SHA를 남기고 recovery13.json에 실효 코드·ID resolver·입력·작업 계보를 고정합니다. prepare_bound는 준비 뒤 입력 해시를 다시 확인하고 prepared.json에 data_manifest와 base 계약의 SHA를 묶으며 _prepared _binding이 이를 다시 읽습니다.

기존 root가 13차인 검사 방법은 공통 명령 란에 있습니다.

시작·worker에는 --plan과 --expected-canonical이 모두 필요하고 일시 정지된 작업을 조회만으로 시작하지 않습니다.

동일 두 후보의 최대 60·45 epoch·각 6시간 계획과 원래 분할·평가를 유지하며 다른 GPU 작업은 종료하지 않습니다.

캐시 부재나 손상은 새 수신으로 우회하지 않습니다.

기록된 Windows unittest는 43개 중 Linux 1개 건너뜀, Docker는 43개 통과입니다.

회귀는 잘못된 ID·추가 AST/텍스트 차이·캐시 변조·중복 기동·실패 상태·계보·보고서 연결을 확인했고 보고서 입력은 합성 자료입니다.

GPU 학습 완료와 최종 성능은 이 검사로 판정할 수 없고 90% 달성을 보장하지 않습니다. 13차 복구는 과거 기록을 DMF 롤백하는 기능이 아닙니다.

### 현재 공개 사본의 원본 대조

불변 Git blob과 original-baseline의 실제 대조에서 7차 기준 16 파일은 11개 일치·2개 부재·3개 상이입니다.

없는 파일은 docs/구현계획.md와 docs/설계.md이며, 다른 파일은 docs/이전검증분석.md·docs/출처와실험계약.md·tests/test_worker.py입니다.

상 이 파일을 모두 개 행 차이로 단정하지 않습니다. 10·12차 의존성을 포함한 전체 original-baseline 21 파일은 16개 일치·2개 부재·3개 상이입니다.

아래 보존 전문이나 과거 설명의 “16 중 13”은 이전의 불충분한 대조이며 현재 판정에는 이 재대조를 적용합니다.

원본 baseline과 과거 원문을 고쳐 결과를 맞추지 않습니다.

### 검증과 원문 연결

보존된 13차 설치 폴더를 cwd로 사용해 `python -B -X utf8 -m unittest discover -s tests -v`와 `python -B -X utf8 verify_sources.py`를 실행합니다.

독립 검토에서 별도 보존한 SHA가 있을 때 `verify_sources.py --expected-canonical`의 값으로 지정합니다.

현재 값을 새 원본 기준으로 쓰지 않습니다.

이 문서 편집에서 검사를 새로 실행한 것으로 쓰지 않으며 위 숫자는 보존 검증 기록입니다.

[요구사항](../../13차/docs/요구사항.md) · [설계](../../13차/docs/설계.md) · [보고서 연결과 미완료 조건](../../13차/docs/보고서.md) · [준비 코드 전체 차이](../comparisons/7-to-13-prepare.patch)


[같은 수준의 프로젝트 안내](../읽기안내/레벨3.md) · [자료 폴더](../../13차) · [전체 비교](../comparisons/12-to-13.md)

[이전 차수의 같은 수준 설명](round-12.md#user-content-reading-level-3) · [다음 차수의 같은 수준 설명](round-14.md#user-content-reading-level-3)


</details>

<details>
<summary><strong>LEVEL 4 · Advanced — 구현·설계·실패 처리</strong></summary>

<a id="reading-level-4"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## LEVEL 4 - Advanced

**정적 파생 본은 7차 prepare_dataset.py를 보존하고 check_overlay의 전체 텍스트·AST 비교로 변경 범위를 제한합니다.**

단순히 정규식 한 줄만 교체했다고 설명하면 ROOT와 원본 SHA 보존 및 실행·보고서 바인딩의 의미를 놓치므로 네 경계와 두 단계 동결을 함께 검토해야 합니다.

| 구현 경계 | 구체 동작 | 차단하는 문제 |
| :--- | :--- | :--- |
| **파생 네 지점** | legacy_match import 추가·ROOT를 7차로 지정·ID 호출 교체·원본 파일 SHA 명시 | 함수·상수·분할·정규화·주석·공백·개행의 추가 변경 |
| **legacy_match/provenance _map** | 마지막 basename을 plitter 또는 street·양의 정수·jpg로 fullmatch 하고 공식 주석 대조 | 부모 경로 숫자·선행 0·확장 자 꼬리·중복·공식 ID 미확인 |
| **_source _binding** | 제품 canonical·base/실효/resolver·공식 입력·이전 작업 결합 | 원본 preparation_sha만으로 실효 전체를 검증하는 혼동 |
| **prepare_bound/_prepared _binding** | 준비 직후 입력 SHA 재대조, 별도 prepared.json에 manifest·base 계약 SHA 고정 | 준비 전 None을 뒤에 조용히 수정하거나 다른 manifest를 소비 |
| **worker 연결** | 원래 start.lock/run.lock·worker 경로·resume_of·동일 작업 검증 | 중복 준비/학습·다른 시도 메타 삽입·과거 실패 삭제 |
| **report_bridge** | 12차 기본 완료 검사 후 validate_recovery·references 재검증, 본문 깊은 복사 보강 | 기존 검증 우회·참조 변조·원문 본문 수정·진행 중 성공 보고서 |

원장 집계는 prior 1,999, previous_round5 3,839, overlap 642, union 5,196입니다.

공식 metadata 대응과 과거 재인코딩 JPEG의 SHA를 구별하며 최대 2,048 축소도 보존 한계입니다.

캐시는 완성 파일의 크기·MD5·SHA·영수증을 다시 읽어 확인하고 새 네트워크 수신으로 회복하지 않습니다. train_pipeline.prepare만 실효 함수로 연결하고 run은 원래 함수를 호출하며 selected·tests·추론·평가는 바꾸지 않습니다.

실행 종료 시 연결을 복원하고 원래 두 후보 60·45 epoch·각 6시간 예산을 유지합니다.

검증 명령은 아래 공통 안내를 사용하고, 기동은 별도 비공개 계획과 외부 expected-canonical에 묶입니다.

기록된 Windows 43 검사 중 POSIX 전용 1개 건너뜀은 Linux flock·/proc 검사를 Docker 43개 통과 기록과 분리해서 읽습니다.

보고서 연결 제어 사례는 합성 데이터로 base 실패·복구 실패·캐시 영수증 재사용·참조 변조를 확인한 것이며 실제 GPU 완료나 90% 보장이 아닙니다.

정상 완료 뒤에만 Word/PDF 두 파일을 새 최종 폴더로 연결합니다.

공개 복제 본에는 원래 자료·모델·계획이 없으며 7차 baseline 16 파일 중 11개 일치·2개 부재·3개 상이를 유지해 설명합니다. 현재 해시로 baseline을 바꾸지 않습니다.

로컬 해시는 같은 권한의 전면 재작성에 대한 서버 인증이 아니고, DMF 문서 병합·롤백은 14차의 별도 적용입니다.

### 현재 공개 사본의 원본 대조

불변 Git blob과 original-baseline의 실제 대조에서 7차 기준 16 파일은 11개 일치·2개 부재·3개 상이입니다.

없는 파일은 docs/구현계획.md와 docs/설계.md이며, 다른 파일은 docs/이전검증분석.md·docs/출처와실험계약.md·tests/test_worker.py입니다.

상 이 파일을 모두 개 행 차이로 단정하지 않습니다. 10·12차 의존성을 포함한 전체 original-baseline 21 파일은 16개 일치·2개 부재·3개 상이입니다.

아래 보존 전문이나 과거 설명의 “16 중 13”은 이전의 불충분한 대조이며 현재 판정에는 이 재대조를 적용합니다.

원본 baseline과 과거 원문을 고쳐 결과를 맞추지 않습니다.

### 검증과 원문 연결

보존된 13차 설치 폴더를 cwd로 사용해 `python -B -X utf8 -m unittest discover -s tests -v`와 `python -B -X utf8 verify_sources.py`를 실행합니다.

독립 검토에서 별도 보존한 SHA가 있을 때 `verify_sources.py --expected-canonical`의 값으로 지정합니다.

현재 값을 새 원본 기준으로 쓰지 않습니다.

이 문서 편집에서 검사를 새로 실행한 것으로 쓰지 않으며 위 숫자는 보존 검증 기록입니다.

[요구사항](../../13차/docs/요구사항.md) · [설계](../../13차/docs/설계.md) · [보고서 연결과 미완료 조건](../../13차/docs/보고서.md) · [준비 코드 전체 차이](../comparisons/7-to-13-prepare.patch)


[같은 수준의 프로젝트 안내](../읽기안내/레벨4.md) · [자료 폴더](../../13차) · [전체 비교](../comparisons/12-to-13.md)

[이전 차수의 같은 수준 설명](round-12.md#user-content-reading-level-4) · [다음 차수의 같은 수준 설명](round-14.md#user-content-reading-level-4)


</details>

<details>
<summary><strong>LEVEL 5 · Expert — 근거·프로토콜·한계 검토</strong></summary>

<a id="reading-level-5"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## LEVEL 5 - Expert

전문 검토에서는 보존 baseline과 파생 제품 canonical의 역할을 분리합니다. verify_sources는 원본·의존성 해시와 제품 UTF-8/Python·JSON 해석을 검사하고, check_overlay는 import·ROOT·ID 매칭 호출·원본 SHA 표현의 네 텍스트 치환 및 AST 변화만 허용합니다.

현재 제품 해시를 원본 baseline으로 대체하는 방식은 계약 검증이 아닙니다.

| 대조 대상 | 명세와 근거 | 검증의 경계 |
| :---: | :--- | :--- |
| **이름·공식 대응** | 마지막 basename의 plitter/street·[1-9][0-9]*·jpg 완전 매칭, 공식 주석·생성 코드 | 부분 검색·0·선행 0·중복·미확인 ID 거부 |
| **원장 분 모** | prior 1,999·5차 3,839·overlap 642·union 5,196 | 이미지 바이트 동일성·새 학습 표본 수와 구별 |
| **시작 전** | source_frozen의 recovery13.json·ID 원장·실효 canonical·공식 입력·부모 작업 SHA | 원본 preparation_sha와 실효/resolver SHA 분리 |
| **준비 후** | prepare_bound의 입력 재대조와 prepared.json, _prepared _binding/validate_recovery | 최종 manifest·base 계약·job/final·계보 연결 |
| **실행** | 원래 worker·잠금·resume_of·기존 캐시 해시·동일 두 후보 계획 | max 60/45 epoch·각 6시간, selected/tests 변경 없음 |
| **보고서** | 기본 완료 계약 후 복구 계약·references·동일 원고 Word/PDF | 실패·진행중 차단, 기존 미완료 문서 보존 |

기록된 43개 검사는 ID·source overlay·캐시·기동·계보·보고서 경계를 검사했습니다.

Windows에서는 Linux 전용 하나를 건너뛰었고 Docker에서는 43개 통과했습니다.

보고서 연결은 합성 fixture였고 실제 GPU 최종 테스트나 90% 달성의 증거가 아닙니다.

검증 방법은 아래 공통 명령을 따르며 actual start/worker에는 독립 검토의 expected-canonical과 비공개 plan이 필요합니다.

조회·문서 작업으로 학습을 시작하지 않습니다.

과거 JPEG의 재인코딩과 최대 2,048 축소 때문에 공식 원본과 byte identity를 주장하지 않습니다.

공개 사본은 7차 기준 16개 중 11개 일치·2개 부재·3개 상이와 대용량 입력·모델·비공개 계획 부재가 있어 원래 동결 설치를 대체하지 못합니다.

캐시를 새 다운로드로 채우거나 baseline을 갱신해 이 한계를 숨기지 않습니다.

로컬 계약의 신원/공격 한계와 14차 DMF 롤백의 별도 범위도 유지합니다.

아래 기존 전문과 전체 비교는 원문 그대로 보존합니다.

### 현재 공개 사본의 원본 대조

불변 Git blob과 original-baseline의 실제 대조에서 7차 기준 16 파일은 11개 일치·2개 부재·3개 상이입니다.

없는 파일은 docs/구현계획.md와 docs/설계.md이며, 다른 파일은 docs/이전검증분석.md·docs/출처와실험계약.md·tests/test_worker.py입니다.

상 이 파일을 모두 개 행 차이로 단정하지 않습니다. 10·12차 의존성을 포함한 전체 original-baseline 21 파일은 16개 일치·2개 부재·3개 상이입니다.

아래 보존 전문이나 과거 설명의 “16 중 13”은 이전의 불충분한 대조이며 현재 판정에는 이 재대조를 적용합니다.

원본 baseline과 과거 원문을 고쳐 결과를 맞추지 않습니다.

### 검증과 원문 연결

보존된 13차 설치 폴더를 cwd로 사용해 `python -B -X utf8 -m unittest discover -s tests -v`와 `python -B -X utf8 verify_sources.py`를 실행합니다.

독립 검토에서 별도 보존한 SHA가 있을 때 `verify_sources.py --expected-canonical`의 값으로 지정합니다.

현재 값을 새 원본 기준으로 쓰지 않습니다.

이 문서 편집에서 검사를 새로 실행한 것으로 쓰지 않으며 위 숫자는 보존 검증 기록입니다.

[요구사항](../../13차/docs/요구사항.md) · [설계](../../13차/docs/설계.md) · [보고서 연결과 미완료 조건](../../13차/docs/보고서.md) · [준비 코드 전체 차이](../comparisons/7-to-13-prepare.patch)


[같은 수준의 프로젝트 안내](../읽기안내/레벨5.md) · [자료 폴더](../../13차) · [전체 비교](../comparisons/12-to-13.md)

[이전 차수의 같은 수준 설명](round-12.md#user-content-reading-level-5) · [다음 차수의 같은 수준 설명](round-14.md#user-content-reading-level-5)

### 전체 상세와 실행 조건

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 13차·기존 실험의 원본 ID 복구와 재개 연결

[13차 폴더](../../13차/) · [설명](../../13차/README.md) · [변경 기록](../../13차/변경기록.md) · [12차와 전체 비교](../comparisons/12-to-13.md)

같은 7차 실험 계획의 보존 이미지 이름을 공식 주석과 과거 저장 코드에 근거해 해석하고 실행과 보고서 계약에 연결하는 소프트웨어입니다.

원본 준비 코드와 계약은 유지하며 실효 준비 코드에는 import, 경로, ID 해석 및 원본 해시 지정의 네 변화만 적용합니다. [원본과 실효 코드 전체 차이](../comparisons/7-to-13-prepare.patch)를 확인할 수 있습니다.

새 데이터나 후보 실험이 아닙니다.

기존 7차 동결 설치 환경과 로컬 자료·모델 캐시가 필요합니다. 7차 기준 16개 중 공개 원문과 일치하는 것은 13개이며 설계 문서 두 개는 공개 저장소에 없고 테스트 파일 하나는 줄바꿈 바이트가 다릅니다.

공개 저장소만 복제하면 원본 해시 검사가 실패할 수 있고 기준 해시를 갱신해 우회하지 않습니다.

Windows 단위 검사 43개 중 Linux 전용 1개가 건너뛰어졌고 Docker에서 43개를 통과했습니다. 보고서 연동은 합성 자료로 검사했습니다. 이는 실제 학습 완료나 성능 달성을 뜻하지 않습니다.

실제 개인 최종 보고서와 저자 설정은 공개하지 않습니다.


</details>

