<!-- ky-reader:start -->
<p align="center"><a href="../../README.md"><img src="../../assets/ky/mark.svg" alt="Home" width="24"/></a> &nbsp; <a href="docker-experiment.md">한국어</a> &nbsp; · &nbsp; <a href="../../en/README.md">English overview</a> &nbsp; · &nbsp; <a href="https://puvkid.github.io/PUVKID/?lang=ko#project=Illegal-Dumping-Detection-Project&amp;view=doc&amp;file=docs%2Fversions%2Fdocker-experiment.md"><strong>웹에서 보기 ↗</strong></a></p>
<p align="center"><a href="#reading-level-1"><img src="../../assets/ky/l1.svg" alt="Level 1 · Beginner" width="16%"/></a> <a href="#reading-level-2"><img src="../../assets/ky/l2.svg" alt="Level 2 · Explorer" width="16%"/></a> <a href="#reading-level-3"><img src="../../assets/ky/l3.svg" alt="Level 3 · Practitioner" width="16%"/></a> <a href="#reading-level-4"><img src="../../assets/ky/l4.svg" alt="Level 4 · Advanced" width="16%"/></a> <a href="#reading-level-5"><img src="../../assets/ky/l5.svg" alt="Level 5 · Expert" width="16%"/></a></p>
<p align="center"><img src="../../assets/ky/rule.svg" alt="" width="560"/></p>
<!-- ky-reader:end -->

<div align="center">

<a name="-이전-도커-실험"></a>

# 이전 도커 실험

**도커 실험의 앱과 설정을 보관합니다.**

폴더 이름만으로 정확한 차수나 시간 순서를 확정하지 않습니다. 비교는 동일 상대 경로 기준이며 용도와 위치가 달라 대부분 추가·삭제로 나타날 수 있습니다.

**기술 분류:** 컴퓨터 비전 · Python · 객체 탐지·실험 자료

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

**도커 실험의 앱과 설정을 보관합니다.**

폴더 이름만으로 정확한 차수나 시간 순서를 확정하지 않습니다. 비교는 동일 상대 경로 기준이며 용도와 위치가 달라 대부분 추가·삭제로 나타날 수 있습니다.

### LEVEL 1 · 실제 동작을 따라 읽기

**도커 실험의 앱과 설정을 보관합니다.**

폴더 이름만으로 정확한 차수나 시간 순서를 확정하지 않습니다. 비교는 동일 상대 경로 기준이며 용도와 위치가 달라 대부분 추가·삭제로 나타날 수 있습니다.

CLI는 명령어와 옵션을 입력해 프로그램을 실행하는 방식입니다.

입력 — 쓰레기 영상·라벨·모델·선택한 차수 설정

처리 — 자료 준비·모델/영상 처리·평가 또는 상태 표시

출력 — 탐지 후보·평가 지표·화면·보고서

### LEVEL 1 · 준비하고 확인할 것

**선택한 차수의 노트북·requirements·Docker 및 설정을 확인합니다.**

데이터셋·학습 가중치·실행 환경은 공개 코드와 별도일 수 있습니다. 이전 차수의 모델을 요구하는 경로는 해당 모델과 계약이 함께 필요합니다.

단일 노트북은 Jupyter에서 설정·데이터·모델 경로를 확인하고 셀 순서를 따릅니다. 모듈화된 차수는 해당 폴더 README의 실행 진입 점과 동결 조건을 따릅니다.

보고서·운영 기록만 있는 묶음은 읽기 자료로 사용합니다.

#### LEVEL 1 · 이 보관본의 의존성 목록

[3차실험/trash_round3/app/requirements-docker.txt](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/requirements-docker.txt)의 실제 항목입니다.

외부 실행 도구와 GPU 드라이버는 별도로 준비합니다.

```text
ultralytics==8.4.160
opencv-python==4.14.0.94
imageio-ffmpeg==0.6.0
requests
PyYAML
matplotlib
```

#### LEVEL 1 · 소스에서 제공하는 CLI 옵션

**진입 소스:** [launcher.py](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/launcher.py)

**정의된 옵션 이름:** `--no-browser`, `--port`, `--self-test`

**진입 소스:** [download.py](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/download.py)

**정의된 옵션 이름:** `--dataset_path`

**진입 소스:** [detector.py](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/detector.py)

**정의된 옵션 이름:** `--model`, `--dataset`, `--round`, `--lrate`, `--use_aug`, `--use_transplants`, `--class_map`

**진입 소스:** [split_dataset.py](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/split_dataset.py)

**정의된 옵션 이름:** `--dataset_dir`, `--test_percentage`, `--val_percentage`, `--nr_trials`


각 옵션의 기본 값·필수값·부작용은 해당 main과 인자 정의를 함께 확인합니다.


<details>
<summary><strong>함수 역할·기본값·입력 거부 조건의 세부 참조</strong></summary>

다음 항목은 이 자료의 Python 소스에 명시된 선언입니다. 전체 분기와 호출 순서는 각 행의 코드 위치에서 이어서 읽을 수 있습니다.

#### LEVEL 1 · [3차실험/trash_round3/app/backend.py](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/backend.py)


| 설정·옵션 | 코드의 선언 |
| :---: | :--- |
| [`ROOT`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/backend.py#L6) | `정의=BASE / 'trash_round3'` |
| [`APP`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/backend.py#L7) | `정의=ROOT / 'app'` |
| [`STATE`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/backend.py#L8) | `정의=APP / 'state'` |
| [`JOBS`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/backend.py#L9) | `정의=STATE / 'jobs'` |
| [`VIDEO_EXT`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/backend.py#L10) | `정의={'.mp4', '.avi', '.mov', '.mkv', '.m4v'}` |

**거부 조건:** [`not any(p.is_relative_to(r.resolve()) for r in [ROOT/'videos',APP/'uploads'])`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/backend.py#L52)

**오류 메시지:** 허용된 영상 폴더가 아닙니다.

**거부 조건:** [`not p.is_file() or p.suffix.lower() not in VIDEO_EXT`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/backend.py#L54)

**오류 메시지:** 영상 파일이 없습니다.

**거부 조건:** [`p.stat().st_size == 0`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/backend.py#L60)

**오류 메시지:** 0바이트 파일입니다. 원본 영상을 다시 복사하세요.

**거부 조건:** [`kind == 'improve' and (ROOT/'experiment_plan.json').exists()`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/backend.py#L77)

**오류 메시지:** 이미 시작한 3차 실험입니다. 중복 학습 대신 현재 작업을 확인하세요.

**거부 조건:** [`kind not in ['improve','detect']`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/backend.py#L80)

**오류 메시지:** 지원하지 않는 작업

**거부 조건:** [`not ok or frame is None`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/backend.py#L65)

**오류 메시지:** 첫 프레임을 읽을 수 없습니다. 복사 완료 여부와 코덱/파일 손상을 확인하세요.

**거부 조건:** [`not math.isfinite(fps) or fps &lt;= 0`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/backend.py#L66)

**오류 메시지:** 유효한 FPS가 없습니다. 영상을 재인코딩하세요.

**거부 조건:** [`any(j.get('state') in ['queued','running'] for j in status()['jobs'])`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/backend.py#L83)

**오류 메시지:** 진행 중인 작업이 있습니다. 완료 후 실행하세요.

**거부 조건:** [`not all(c.isalnum() or c=='_' for c in args['job'])`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/backend.py#L118)

**오류 메시지:** 잘못된 작업 ID


#### LEVEL 1 · [3차실험/trash_round3/app/data_pipeline.py](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/data_pipeline.py)


| 설정·옵션 | 코드의 선언 |
| :---: | :--- |
| [`REF`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/data_pipeline.py#L9) | `정의=ROOT/'data/reference'` |
| [`FULL`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/data_pipeline.py#L10) | `정의=ROOT/'data/full'` |
| [`SEED`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/data_pipeline.py#L11) | `정의=20261013` |

#### LEVEL 1 · [3차실험/trash_round3/app/detector.py](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/detector.py)


**거부 조건:** [`not any(weights.is_relative_to(r.resolve()) for r in [ROOT/'runs']) or not weights.is_file() or weights.suffix!='.pt'`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/detector.py#L60)

**오류 메시지:** 학습된 best.pt를 선택하세요.

**거부 조건:** [`not(0&lt;=seconds&lt;=86400 and 1&lt;=abandon&lt;=600 and 0&lt;=leave&lt;=120 and .01&lt;=conf&lt;=1 and 0&lt;=baseline&lt;=60)`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/detector.py#L63)

**오류 메시지:** 탐지 설정 범위 오류

**거부 조건:** [`any(len(m.names)!=1 or m.names[0]!='trash' for m in trash)`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/detector.py#L73)

**오류 메시지:** 1-class trash 학습 모델이 아닙니다.

**거부 조건:** [`total&lt;=0`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/detector.py#L77)

**오류 메시지:** 처리할 프레임이 없습니다.

**거부 조건:** [`len(roi)&lt;3 or any(len(v)!=2 or not all(isinstance(x,(int,float)) and math.isfinite(x) and 0&lt;=x&lt;=1 for x in v) for v in roi)`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/detector.py#L66)

**오류 메시지:** 구역은 0~1 좌표의 다각형이어야 합니다.


#### LEVEL 1 · [3차실험/trash_round3/app/launcher.py](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/launcher.py)


**설정·옵션:** [`--no-browser`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/launcher.py#L132)

**코드의 선언:** `action='store_true'`

**설정·옵션:** [`--port`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/launcher.py#L132)

**코드의 선언:** `type=int; default=0`

**설정·옵션:** [`--self-test`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/launcher.py#L133)

**코드의 선언:** `action='store_true'`

**설정·옵션:** [`CONTAINER`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/launcher.py#L7)

**코드의 선언:** `정의='2026-2'`

**설정·옵션:** [`ASSETS`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/launcher.py#L9)

**코드의 선언:** `정의=Path(getattr(sys,'_MEIPASS',Path(__file__).resolve().parent))`

**설정·옵션:** [`CACHE`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/launcher.py#L11)

**코드의 선언:** `정의=Path(os.environ.get('LOCALAPPDATA',tempfile.gettempdir()))/'TrashDetector3'`

**설정·옵션:** [`DOCKER`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/launcher.py#L13)

**코드의 선언:** `정의='docker'`

**설정·옵션:** [`FLAGS`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/launcher.py#L14)

**코드의 선언:** `정의=subprocess.CREATE_NO_WINDOW if os.name=='nt' else 0`


**거부 조건:** [`'..' in p.parts or not p.is_relative_to(PurePosixPath(REMOTE+'/results'))`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/launcher.py#L58)

**오류 메시지:** 잘못된 결과 경로

**거부 조건:** [`not 0&lt;length&lt;1024*1024`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/launcher.py#L121)

**오류 메시지:** 잘못된 요청 크기

**거부 조건:** [`ext not in {'.mp4','.avi','.mov','.mkv','.m4v'}`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/launcher.py#L108)

**오류 메시지:** 지원하지 않는 영상 확장자

**거부 조건:** [`not 0&lt;length&lt;=4*1024**3`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/launcher.py#L109)

**오류 메시지:** 파일 크기는 0 초과 4GB 이하이어야 합니다.

**거부 조건:** [`not chunk`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/launcher.py#L116)

**오류 메시지:** 영상 업로드가 중단되었습니다.


#### LEVEL 1 · [3차실험/trash_round3/app/make_report.py](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/make_report.py)


| 설정·옵션 | 코드의 선언 |
| :---: | :--- |
| [`APP`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/make_report.py#L10) | `정의=Path(__file__).resolve().parent` |
| [`OUT`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/make_report.py#L11) | `정의=ROOT/'report'` |

#### LEVEL 1 · [3차실험/trash_round3/data/taco/detector/detector.py](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/detector.py)


**설정·옵션:** [`command`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/detector.py#L201)

**코드의 선언:** `help="Opt: 'train', 'evaluate', 'test'"`

**설정·옵션:** [`--model`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/detector.py#L202)

**코드의 선언:** `required=True; help="Path to weights .h5 file or 'coco'"`

**설정·옵션:** [`--dataset`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/detector.py#L203)

**코드의 선언:** `required=True; help='Directory of the dataset'`

**설정·옵션:** [`--round`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/detector.py#L204)

**코드의 선언:** `required=True; type=int; help='Split number'`

**설정·옵션:** [`--lrate`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/detector.py#L205)

**코드의 선언:** `required=False; default=0.001; type=float; help='learning rate'`

**설정·옵션:** [`--use_aug`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/detector.py#L206)

**코드의 선언:** `action='store_true'`

**설정·옵션:** [`--use_transplants`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/detector.py#L208)

**코드의 선언:** `required=False; default=None; help='Path to transplanted dataset'`

**설정·옵션:** [`--class_map`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/detector.py#L209)

**코드의 선언:** `required=True; help=' Target classes'`

**설정·옵션:** [`ROOT_DIR`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/detector.py#L60)

**코드의 선언:** `정의=os.path.abspath("./models")`

**설정·옵션:** [`COCO_MODEL_PATH`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/detector.py#L63)

**코드의 선언:** `정의=os.path.join(ROOT_DIR, "mask_rcnn_coco.h5")`

**설정·옵션:** [`DEFAULT_LOGS_DIR`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/detector.py#L66)

**코드의 선언:** `정의=os.path.join(ROOT_DIR, "logs")`


#### LEVEL 1 · [3차실험/trash_round3/data/taco/detector/split_dataset.py](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/split_dataset.py)


**설정·옵션:** [`--dataset_dir`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/split_dataset.py#L10)

**코드의 선언:** `required=True; help='Path to dataset annotations'`

**설정·옵션:** [`--test_percentage`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/split_dataset.py#L11)

**코드의 선언:** `type=int; default=10; required=False; help='Percentage of images used for the testing set'`

**설정·옵션:** [`--val_percentage`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/split_dataset.py#L12)

**코드의 선언:** `type=int; default=10; required=False; help='Percentage of images used for the validation set'`

**설정·옵션:** [`--nr_trials`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/split_dataset.py#L13)

**코드의 선언:** `type=int; default=10; required=False; help='Number of splits'`


#### LEVEL 1 · [3차실험/trash_round3/data/taco/detector/visualize.py](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/visualize.py)


| 설정·옵션 | 코드의 선언 |
| :---: | :--- |
| [`ROOT_DIR`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/visualize.py#L25) | `정의=os.path.abspath("../")` |

#### LEVEL 1 · [3차실험/trash_round3/data/taco/download.py](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/download.py)


**설정·옵션:** [`--dataset_path`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/download.py#L15)

**코드의 선언:** `required=False; default='./data/annotations.json'; help='Path to annotations'`


</details>

1. 이 묶음이 학습·추론·화면·보고서 중 무엇을 제공하는지 아래 고유 내용을 확인합니다.
2. 실제 데이터·모델·동결 설정과 보존 소스의 대응을 확인합니다.
3. 해당 차수의 실행 안내에 따라 처리하거나 이미 생성된 결과를 읽습니다.
4. 결과의 자료 출처·분할·선택 정책·측정 범위를 함께 확인합니다.

### LEVEL 1 · 결과와 주의할 범위

**precision·recall·mAP와 입력 데이터·분할·정책 선택 단계를 함께 읽습니다.**

객체 탐지, 영상 사건 후보, 실제 투기 행위 판단은 다른 평가 대상입니다. 목표 90%와 완료된 시험 성적을 구분합니다.

| 상황 | 확인할 내용 |
| :--- | :--- |
| **학습 또는 화면이 시작되지 않음** | 해당 차수 환경·모델·데이터·설정 경로를 확인합니다.<br>화면 전용 차수는 학습 코드의 대체물이 아닙니다. |
| **원본 계약 검사 실패** | 원래 코드·설정·자료 해시를 대조합니다.<br>현재 해시로 기준을 바꿔 우회하지 않습니다. |
| **지표 해석이 어려움** | 검증으로 선택한 정책과 고정 테스트, 기존 시험과 새 출처 외부 시험을 구분합니다. |

[자료 폴더](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98) · [직전 비교·자료 범위](../comparisons/docker-to-3.md) · [이 차수의 원래 전체 상세](#user-content-reading-level-5)


</details>

<details>
<summary><strong>LEVEL 2 · Explorer — 구성과 연결 원리</strong></summary>

<a id="reading-level-2"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## LEVEL 2 - Explorer

### LEVEL 2 · 목적과 구성의 연결

**도커 실험의 앱과 설정을 보관합니다.**

폴더 이름만으로 정확한 차수나 시간 순서를 확정하지 않습니다. 비교는 동일 상대 경로 기준이며 용도와 위치가 달라 대부분 추가·삭제로 나타날 수 있습니다.

도커 실험의 앱과 설정을 보관합니다. 폴더 이름만으로 정확한 차수나 시간 순서를 확정하지 않습니다. 비교는 동일 상대 경로 기준이며 용도와 위치가 달라 대부분 추가·삭제로 나타날 수 있습니다.

### LEVEL 2 · 입력에서 출력으로

| 단계 | 내용 |
| :---: | :--- |
| **입력** | 쓰레기 영상·라벨·모델·선택한 차수 설정 |
| **처리** | 자료 준비·모델/영상 처리·평가 또는 상태 표시 |
| **출력** | 탐지 후보·평가 지표·화면·보고서 |

입력·처리·출력은 위의 같은 자료 흐름을 다른 단계에서 읽는 기준입니다. 처리 조건과 출력의 의미를 함께 확인합니다.

### LEVEL 2 · 설정과 처리 순서의 관계

1.

이 묶음이 학습·추론·화면·보고서 중 무엇을 제공하는지 아래 고유 내용을 확인합니다.
2. 실제 데이터·모델·동결 설정과 보존 소스의 대응을 확인합니다.
3. 해당 차수의 실행 안내에 따라 처리하거나 이미 생성된 결과를 읽습니다.
4. 결과의 자료 출처·분할·선택 정책·측정 범위를 함께 확인합니다.

선택한 차수의 노트북·requirements·Docker 및 설정을 확인합니다. 데이터셋·학습 가중치·실행 환경은 공개 코드와 별도일 수 있습니다. 이전 차수의 모델을 요구하는 경로는 해당 모델과 계약이 함께 필요합니다.

단일 노트북은 Jupyter에서 설정·데이터·모델 경로를 확인하고 셀 순서를 따릅니다. 모듈화된 차수는 해당 폴더 README의 실행 진입 점과 동결 조건을 따릅니다.

보고서·운영 기록만 있는 묶음은 읽기 자료로 사용합니다.

#### LEVEL 2 · 이 보관본의 의존성 목록

[3차실험/trash_round3/app/requirements-docker.txt](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/requirements-docker.txt)의 실제 항목입니다.

외부 실행 도구와 GPU 드라이버는 별도로 준비합니다.

```text
ultralytics==8.4.160
opencv-python==4.14.0.94
imageio-ffmpeg==0.6.0
requests
PyYAML
matplotlib
```

#### LEVEL 2 · 소스에서 제공하는 CLI 옵션

**진입 소스:** [launcher.py](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/launcher.py)

**정의된 옵션 이름:** `--no-browser`, `--port`, `--self-test`

**진입 소스:** [download.py](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/download.py)

**정의된 옵션 이름:** `--dataset_path`

**진입 소스:** [detector.py](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/detector.py)

**정의된 옵션 이름:** `--model`, `--dataset`, `--round`, `--lrate`, `--use_aug`, `--use_transplants`, `--class_map`

**진입 소스:** [split_dataset.py](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/split_dataset.py)

**정의된 옵션 이름:** `--dataset_dir`, `--test_percentage`, `--val_percentage`, `--nr_trials`


각 옵션의 기본 값·필수값·부작용은 해당 main과 인자 정의를 함께 확인합니다.


<details>
<summary><strong>함수 역할·기본값·입력 거부 조건의 세부 참조</strong></summary>

다음 항목은 이 자료의 Python 소스에 명시된 선언입니다. 전체 분기와 호출 순서는 각 행의 코드 위치에서 이어서 읽을 수 있습니다.

#### LEVEL 2 · [3차실험/trash_round3/app/backend.py](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/backend.py)


| 설정·옵션 | 코드의 선언 |
| :---: | :--- |
| [`ROOT`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/backend.py#L6) | `정의=BASE / 'trash_round3'` |
| [`APP`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/backend.py#L7) | `정의=ROOT / 'app'` |
| [`STATE`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/backend.py#L8) | `정의=APP / 'state'` |
| [`JOBS`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/backend.py#L9) | `정의=STATE / 'jobs'` |
| [`VIDEO_EXT`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/backend.py#L10) | `정의={'.mp4', '.avi', '.mov', '.mkv', '.m4v'}` |

**거부 조건:** [`not any(p.is_relative_to(r.resolve()) for r in [ROOT/'videos',APP/'uploads'])`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/backend.py#L52)

**오류 메시지:** 허용된 영상 폴더가 아닙니다.

**거부 조건:** [`not p.is_file() or p.suffix.lower() not in VIDEO_EXT`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/backend.py#L54)

**오류 메시지:** 영상 파일이 없습니다.

**거부 조건:** [`p.stat().st_size == 0`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/backend.py#L60)

**오류 메시지:** 0바이트 파일입니다. 원본 영상을 다시 복사하세요.

**거부 조건:** [`kind == 'improve' and (ROOT/'experiment_plan.json').exists()`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/backend.py#L77)

**오류 메시지:** 이미 시작한 3차 실험입니다. 중복 학습 대신 현재 작업을 확인하세요.

**거부 조건:** [`kind not in ['improve','detect']`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/backend.py#L80)

**오류 메시지:** 지원하지 않는 작업

**거부 조건:** [`not ok or frame is None`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/backend.py#L65)

**오류 메시지:** 첫 프레임을 읽을 수 없습니다. 복사 완료 여부와 코덱/파일 손상을 확인하세요.

**거부 조건:** [`not math.isfinite(fps) or fps &lt;= 0`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/backend.py#L66)

**오류 메시지:** 유효한 FPS가 없습니다. 영상을 재인코딩하세요.

**거부 조건:** [`any(j.get('state') in ['queued','running'] for j in status()['jobs'])`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/backend.py#L83)

**오류 메시지:** 진행 중인 작업이 있습니다. 완료 후 실행하세요.

**거부 조건:** [`not all(c.isalnum() or c=='_' for c in args['job'])`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/backend.py#L118)

**오류 메시지:** 잘못된 작업 ID


#### LEVEL 2 · [3차실험/trash_round3/app/data_pipeline.py](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/data_pipeline.py)


| 설정·옵션 | 코드의 선언 |
| :---: | :--- |
| [`REF`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/data_pipeline.py#L9) | `정의=ROOT/'data/reference'` |
| [`FULL`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/data_pipeline.py#L10) | `정의=ROOT/'data/full'` |
| [`SEED`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/data_pipeline.py#L11) | `정의=20261013` |

#### LEVEL 2 · [3차실험/trash_round3/app/detector.py](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/detector.py)


**거부 조건:** [`not any(weights.is_relative_to(r.resolve()) for r in [ROOT/'runs']) or not weights.is_file() or weights.suffix!='.pt'`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/detector.py#L60)

**오류 메시지:** 학습된 best.pt를 선택하세요.

**거부 조건:** [`not(0&lt;=seconds&lt;=86400 and 1&lt;=abandon&lt;=600 and 0&lt;=leave&lt;=120 and .01&lt;=conf&lt;=1 and 0&lt;=baseline&lt;=60)`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/detector.py#L63)

**오류 메시지:** 탐지 설정 범위 오류

**거부 조건:** [`any(len(m.names)!=1 or m.names[0]!='trash' for m in trash)`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/detector.py#L73)

**오류 메시지:** 1-class trash 학습 모델이 아닙니다.

**거부 조건:** [`total&lt;=0`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/detector.py#L77)

**오류 메시지:** 처리할 프레임이 없습니다.

**거부 조건:** [`len(roi)&lt;3 or any(len(v)!=2 or not all(isinstance(x,(int,float)) and math.isfinite(x) and 0&lt;=x&lt;=1 for x in v) for v in roi)`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/detector.py#L66)

**오류 메시지:** 구역은 0~1 좌표의 다각형이어야 합니다.


#### LEVEL 2 · [3차실험/trash_round3/app/launcher.py](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/launcher.py)


**설정·옵션:** [`--no-browser`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/launcher.py#L132)

**코드의 선언:** `action='store_true'`

**설정·옵션:** [`--port`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/launcher.py#L132)

**코드의 선언:** `type=int; default=0`

**설정·옵션:** [`--self-test`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/launcher.py#L133)

**코드의 선언:** `action='store_true'`

**설정·옵션:** [`CONTAINER`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/launcher.py#L7)

**코드의 선언:** `정의='2026-2'`

**설정·옵션:** [`ASSETS`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/launcher.py#L9)

**코드의 선언:** `정의=Path(getattr(sys,'_MEIPASS',Path(__file__).resolve().parent))`

**설정·옵션:** [`CACHE`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/launcher.py#L11)

**코드의 선언:** `정의=Path(os.environ.get('LOCALAPPDATA',tempfile.gettempdir()))/'TrashDetector3'`

**설정·옵션:** [`DOCKER`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/launcher.py#L13)

**코드의 선언:** `정의='docker'`

**설정·옵션:** [`FLAGS`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/launcher.py#L14)

**코드의 선언:** `정의=subprocess.CREATE_NO_WINDOW if os.name=='nt' else 0`


**거부 조건:** [`'..' in p.parts or not p.is_relative_to(PurePosixPath(REMOTE+'/results'))`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/launcher.py#L58)

**오류 메시지:** 잘못된 결과 경로

**거부 조건:** [`not 0&lt;length&lt;1024*1024`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/launcher.py#L121)

**오류 메시지:** 잘못된 요청 크기

**거부 조건:** [`ext not in {'.mp4','.avi','.mov','.mkv','.m4v'}`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/launcher.py#L108)

**오류 메시지:** 지원하지 않는 영상 확장자

**거부 조건:** [`not 0&lt;length&lt;=4*1024**3`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/launcher.py#L109)

**오류 메시지:** 파일 크기는 0 초과 4GB 이하이어야 합니다.

**거부 조건:** [`not chunk`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/launcher.py#L116)

**오류 메시지:** 영상 업로드가 중단되었습니다.


#### LEVEL 2 · [3차실험/trash_round3/app/make_report.py](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/make_report.py)


| 설정·옵션 | 코드의 선언 |
| :---: | :--- |
| [`APP`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/make_report.py#L10) | `정의=Path(__file__).resolve().parent` |
| [`OUT`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/make_report.py#L11) | `정의=ROOT/'report'` |

#### LEVEL 2 · [3차실험/trash_round3/data/taco/detector/detector.py](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/detector.py)


**설정·옵션:** [`command`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/detector.py#L201)

**코드의 선언:** `help="Opt: 'train', 'evaluate', 'test'"`

**설정·옵션:** [`--model`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/detector.py#L202)

**코드의 선언:** `required=True; help="Path to weights .h5 file or 'coco'"`

**설정·옵션:** [`--dataset`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/detector.py#L203)

**코드의 선언:** `required=True; help='Directory of the dataset'`

**설정·옵션:** [`--round`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/detector.py#L204)

**코드의 선언:** `required=True; type=int; help='Split number'`

**설정·옵션:** [`--lrate`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/detector.py#L205)

**코드의 선언:** `required=False; default=0.001; type=float; help='learning rate'`

**설정·옵션:** [`--use_aug`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/detector.py#L206)

**코드의 선언:** `action='store_true'`

**설정·옵션:** [`--use_transplants`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/detector.py#L208)

**코드의 선언:** `required=False; default=None; help='Path to transplanted dataset'`

**설정·옵션:** [`--class_map`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/detector.py#L209)

**코드의 선언:** `required=True; help=' Target classes'`

**설정·옵션:** [`ROOT_DIR`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/detector.py#L60)

**코드의 선언:** `정의=os.path.abspath("./models")`

**설정·옵션:** [`COCO_MODEL_PATH`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/detector.py#L63)

**코드의 선언:** `정의=os.path.join(ROOT_DIR, "mask_rcnn_coco.h5")`

**설정·옵션:** [`DEFAULT_LOGS_DIR`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/detector.py#L66)

**코드의 선언:** `정의=os.path.join(ROOT_DIR, "logs")`


#### LEVEL 2 · [3차실험/trash_round3/data/taco/detector/split_dataset.py](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/split_dataset.py)


**설정·옵션:** [`--dataset_dir`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/split_dataset.py#L10)

**코드의 선언:** `required=True; help='Path to dataset annotations'`

**설정·옵션:** [`--test_percentage`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/split_dataset.py#L11)

**코드의 선언:** `type=int; default=10; required=False; help='Percentage of images used for the testing set'`

**설정·옵션:** [`--val_percentage`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/split_dataset.py#L12)

**코드의 선언:** `type=int; default=10; required=False; help='Percentage of images used for the validation set'`

**설정·옵션:** [`--nr_trials`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/split_dataset.py#L13)

**코드의 선언:** `type=int; default=10; required=False; help='Number of splits'`


#### LEVEL 2 · [3차실험/trash_round3/data/taco/detector/visualize.py](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/visualize.py)


| 설정·옵션 | 코드의 선언 |
| :---: | :--- |
| [`ROOT_DIR`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/visualize.py#L25) | `정의=os.path.abspath("../")` |

#### LEVEL 2 · [3차실험/trash_round3/data/taco/download.py](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/download.py)


**설정·옵션:** [`--dataset_path`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/download.py#L15)

**코드의 선언:** `required=False; default='./data/annotations.json'; help='Path to annotations'`


</details>

### LEVEL 2 · 관측과 해석을 구분하기

**precision·recall·mAP와 입력 데이터·분할·정책 선택 단계를 함께 읽습니다.**

객체 탐지, 영상 사건 후보, 실제 투기 행위 판단은 다른 평가 대상입니다. 목표 90%와 완료된 시험 성적을 구분합니다.

| 상황 | 확인할 내용 |
| :--- | :--- |
| **학습 또는 화면이 시작되지 않음** | 해당 차수 환경·모델·데이터·설정 경로를 확인합니다.<br>화면 전용 차수는 학습 코드의 대체물이 아닙니다. |
| **원본 계약 검사 실패** | 원래 코드·설정·자료 해시를 대조합니다.<br>현재 해시로 기준을 바꿔 우회하지 않습니다. |
| **지표 해석이 어려움** | 검증으로 선택한 정책과 고정 테스트, 기존 시험과 새 출처 외부 시험을 구분합니다. |

[자료 폴더](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98) · [직전 비교·자료 범위](../comparisons/docker-to-3.md) · [이 차수의 원래 전체 상세](#user-content-reading-level-5)


</details>

<details>
<summary><strong>LEVEL 3 · Practitioner — 준비·실행·결과 확인</strong></summary>

<a id="reading-level-3"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## LEVEL 3 - Practitioner

### LEVEL 3 · 이 차수를 준비하는 범위

**도커 실험의 앱과 설정을 보관합니다.**

폴더 이름만으로 정확한 차수나 시간 순서를 확정하지 않습니다. 비교는 동일 상대 경로 기준이며 용도와 위치가 달라 대부분 추가·삭제로 나타날 수 있습니다.

선택한 차수의 노트북·requirements·Docker 및 설정을 확인합니다. 데이터셋·학습 가중치·실행 환경은 공개 코드와 별도일 수 있습니다. 이전 차수의 모델을 요구하는 경로는 해당 모델과 계약이 함께 필요합니다.

단일 노트북은 Jupyter에서 설정·데이터·모델 경로를 확인하고 셀 순서를 따릅니다. 모듈화된 차수는 해당 폴더 README의 실행 진입 점과 동결 조건을 따릅니다.

보고서·운영 기록만 있는 묶음은 읽기 자료로 사용합니다.

#### LEVEL 3 · 이 보관본의 의존성 목록

[3차실험/trash_round3/app/requirements-docker.txt](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/requirements-docker.txt)의 실제 항목입니다.

외부 실행 도구와 GPU 드라이버는 별도로 준비합니다.

```text
ultralytics==8.4.160
opencv-python==4.14.0.94
imageio-ffmpeg==0.6.0
requests
PyYAML
matplotlib
```

#### LEVEL 3 · 소스에서 제공하는 CLI 옵션

**진입 소스:** [launcher.py](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/launcher.py)

**정의된 옵션 이름:** `--no-browser`, `--port`, `--self-test`

**진입 소스:** [download.py](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/download.py)

**정의된 옵션 이름:** `--dataset_path`

**진입 소스:** [detector.py](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/detector.py)

**정의된 옵션 이름:** `--model`, `--dataset`, `--round`, `--lrate`, `--use_aug`, `--use_transplants`, `--class_map`

**진입 소스:** [split_dataset.py](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/split_dataset.py)

**정의된 옵션 이름:** `--dataset_dir`, `--test_percentage`, `--val_percentage`, `--nr_trials`


각 옵션의 기본 값·필수값·부작용은 해당 main과 인자 정의를 함께 확인합니다.


<details>
<summary><strong>함수 역할·기본값·입력 거부 조건의 세부 참조</strong></summary>

다음 항목은 이 자료의 Python 소스에 명시된 선언입니다. 전체 분기와 호출 순서는 각 행의 코드 위치에서 이어서 읽을 수 있습니다.

#### LEVEL 3 · [3차실험/trash_round3/app/backend.py](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/backend.py)


| 설정·옵션 | 코드의 선언 |
| :---: | :--- |
| [`ROOT`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/backend.py#L6) | `정의=BASE / 'trash_round3'` |
| [`APP`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/backend.py#L7) | `정의=ROOT / 'app'` |
| [`STATE`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/backend.py#L8) | `정의=APP / 'state'` |
| [`JOBS`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/backend.py#L9) | `정의=STATE / 'jobs'` |
| [`VIDEO_EXT`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/backend.py#L10) | `정의={'.mp4', '.avi', '.mov', '.mkv', '.m4v'}` |

**거부 조건:** [`not any(p.is_relative_to(r.resolve()) for r in [ROOT/'videos',APP/'uploads'])`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/backend.py#L52)

**오류 메시지:** 허용된 영상 폴더가 아닙니다.

**거부 조건:** [`not p.is_file() or p.suffix.lower() not in VIDEO_EXT`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/backend.py#L54)

**오류 메시지:** 영상 파일이 없습니다.

**거부 조건:** [`p.stat().st_size == 0`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/backend.py#L60)

**오류 메시지:** 0바이트 파일입니다. 원본 영상을 다시 복사하세요.

**거부 조건:** [`kind == 'improve' and (ROOT/'experiment_plan.json').exists()`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/backend.py#L77)

**오류 메시지:** 이미 시작한 3차 실험입니다. 중복 학습 대신 현재 작업을 확인하세요.

**거부 조건:** [`kind not in ['improve','detect']`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/backend.py#L80)

**오류 메시지:** 지원하지 않는 작업

**거부 조건:** [`not ok or frame is None`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/backend.py#L65)

**오류 메시지:** 첫 프레임을 읽을 수 없습니다. 복사 완료 여부와 코덱/파일 손상을 확인하세요.

**거부 조건:** [`not math.isfinite(fps) or fps &lt;= 0`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/backend.py#L66)

**오류 메시지:** 유효한 FPS가 없습니다. 영상을 재인코딩하세요.

**거부 조건:** [`any(j.get('state') in ['queued','running'] for j in status()['jobs'])`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/backend.py#L83)

**오류 메시지:** 진행 중인 작업이 있습니다. 완료 후 실행하세요.

**거부 조건:** [`not all(c.isalnum() or c=='_' for c in args['job'])`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/backend.py#L118)

**오류 메시지:** 잘못된 작업 ID


#### LEVEL 3 · [3차실험/trash_round3/app/data_pipeline.py](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/data_pipeline.py)


| 설정·옵션 | 코드의 선언 |
| :---: | :--- |
| [`REF`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/data_pipeline.py#L9) | `정의=ROOT/'data/reference'` |
| [`FULL`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/data_pipeline.py#L10) | `정의=ROOT/'data/full'` |
| [`SEED`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/data_pipeline.py#L11) | `정의=20261013` |

#### LEVEL 3 · [3차실험/trash_round3/app/detector.py](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/detector.py)


**거부 조건:** [`not any(weights.is_relative_to(r.resolve()) for r in [ROOT/'runs']) or not weights.is_file() or weights.suffix!='.pt'`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/detector.py#L60)

**오류 메시지:** 학습된 best.pt를 선택하세요.

**거부 조건:** [`not(0&lt;=seconds&lt;=86400 and 1&lt;=abandon&lt;=600 and 0&lt;=leave&lt;=120 and .01&lt;=conf&lt;=1 and 0&lt;=baseline&lt;=60)`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/detector.py#L63)

**오류 메시지:** 탐지 설정 범위 오류

**거부 조건:** [`any(len(m.names)!=1 or m.names[0]!='trash' for m in trash)`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/detector.py#L73)

**오류 메시지:** 1-class trash 학습 모델이 아닙니다.

**거부 조건:** [`total&lt;=0`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/detector.py#L77)

**오류 메시지:** 처리할 프레임이 없습니다.

**거부 조건:** [`len(roi)&lt;3 or any(len(v)!=2 or not all(isinstance(x,(int,float)) and math.isfinite(x) and 0&lt;=x&lt;=1 for x in v) for v in roi)`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/detector.py#L66)

**오류 메시지:** 구역은 0~1 좌표의 다각형이어야 합니다.


#### LEVEL 3 · [3차실험/trash_round3/app/launcher.py](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/launcher.py)


**설정·옵션:** [`--no-browser`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/launcher.py#L132)

**코드의 선언:** `action='store_true'`

**설정·옵션:** [`--port`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/launcher.py#L132)

**코드의 선언:** `type=int; default=0`

**설정·옵션:** [`--self-test`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/launcher.py#L133)

**코드의 선언:** `action='store_true'`

**설정·옵션:** [`CONTAINER`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/launcher.py#L7)

**코드의 선언:** `정의='2026-2'`

**설정·옵션:** [`ASSETS`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/launcher.py#L9)

**코드의 선언:** `정의=Path(getattr(sys,'_MEIPASS',Path(__file__).resolve().parent))`

**설정·옵션:** [`CACHE`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/launcher.py#L11)

**코드의 선언:** `정의=Path(os.environ.get('LOCALAPPDATA',tempfile.gettempdir()))/'TrashDetector3'`

**설정·옵션:** [`DOCKER`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/launcher.py#L13)

**코드의 선언:** `정의='docker'`

**설정·옵션:** [`FLAGS`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/launcher.py#L14)

**코드의 선언:** `정의=subprocess.CREATE_NO_WINDOW if os.name=='nt' else 0`


**거부 조건:** [`'..' in p.parts or not p.is_relative_to(PurePosixPath(REMOTE+'/results'))`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/launcher.py#L58)

**오류 메시지:** 잘못된 결과 경로

**거부 조건:** [`not 0&lt;length&lt;1024*1024`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/launcher.py#L121)

**오류 메시지:** 잘못된 요청 크기

**거부 조건:** [`ext not in {'.mp4','.avi','.mov','.mkv','.m4v'}`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/launcher.py#L108)

**오류 메시지:** 지원하지 않는 영상 확장자

**거부 조건:** [`not 0&lt;length&lt;=4*1024**3`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/launcher.py#L109)

**오류 메시지:** 파일 크기는 0 초과 4GB 이하이어야 합니다.

**거부 조건:** [`not chunk`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/launcher.py#L116)

**오류 메시지:** 영상 업로드가 중단되었습니다.


#### LEVEL 3 · [3차실험/trash_round3/app/make_report.py](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/make_report.py)


| 설정·옵션 | 코드의 선언 |
| :---: | :--- |
| [`APP`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/make_report.py#L10) | `정의=Path(__file__).resolve().parent` |
| [`OUT`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/make_report.py#L11) | `정의=ROOT/'report'` |

#### LEVEL 3 · [3차실험/trash_round3/data/taco/detector/detector.py](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/detector.py)


**설정·옵션:** [`command`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/detector.py#L201)

**코드의 선언:** `help="Opt: 'train', 'evaluate', 'test'"`

**설정·옵션:** [`--model`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/detector.py#L202)

**코드의 선언:** `required=True; help="Path to weights .h5 file or 'coco'"`

**설정·옵션:** [`--dataset`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/detector.py#L203)

**코드의 선언:** `required=True; help='Directory of the dataset'`

**설정·옵션:** [`--round`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/detector.py#L204)

**코드의 선언:** `required=True; type=int; help='Split number'`

**설정·옵션:** [`--lrate`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/detector.py#L205)

**코드의 선언:** `required=False; default=0.001; type=float; help='learning rate'`

**설정·옵션:** [`--use_aug`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/detector.py#L206)

**코드의 선언:** `action='store_true'`

**설정·옵션:** [`--use_transplants`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/detector.py#L208)

**코드의 선언:** `required=False; default=None; help='Path to transplanted dataset'`

**설정·옵션:** [`--class_map`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/detector.py#L209)

**코드의 선언:** `required=True; help=' Target classes'`

**설정·옵션:** [`ROOT_DIR`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/detector.py#L60)

**코드의 선언:** `정의=os.path.abspath("./models")`

**설정·옵션:** [`COCO_MODEL_PATH`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/detector.py#L63)

**코드의 선언:** `정의=os.path.join(ROOT_DIR, "mask_rcnn_coco.h5")`

**설정·옵션:** [`DEFAULT_LOGS_DIR`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/detector.py#L66)

**코드의 선언:** `정의=os.path.join(ROOT_DIR, "logs")`


#### LEVEL 3 · [3차실험/trash_round3/data/taco/detector/split_dataset.py](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/split_dataset.py)


**설정·옵션:** [`--dataset_dir`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/split_dataset.py#L10)

**코드의 선언:** `required=True; help='Path to dataset annotations'`

**설정·옵션:** [`--test_percentage`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/split_dataset.py#L11)

**코드의 선언:** `type=int; default=10; required=False; help='Percentage of images used for the testing set'`

**설정·옵션:** [`--val_percentage`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/split_dataset.py#L12)

**코드의 선언:** `type=int; default=10; required=False; help='Percentage of images used for the validation set'`

**설정·옵션:** [`--nr_trials`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/split_dataset.py#L13)

**코드의 선언:** `type=int; default=10; required=False; help='Number of splits'`


#### LEVEL 3 · [3차실험/trash_round3/data/taco/detector/visualize.py](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/visualize.py)


| 설정·옵션 | 코드의 선언 |
| :---: | :--- |
| [`ROOT_DIR`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/visualize.py#L25) | `정의=os.path.abspath("../")` |

#### LEVEL 3 · [3차실험/trash_round3/data/taco/download.py](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/download.py)


**설정·옵션:** [`--dataset_path`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/download.py#L15)

**코드의 선언:** `required=False; default='./data/annotations.json'; help='Path to annotations'`


</details>

### LEVEL 3 · 실제 사용·실험 순서

1.

이 묶음이 학습·추론·화면·보고서 중 무엇을 제공하는지 아래 고유 내용을 확인합니다.
2. 실제 데이터·모델·동결 설정과 보존 소스의 대응을 확인합니다.
3. 해당 차수의 실행 안내에 따라 처리하거나 이미 생성된 결과를 읽습니다.
4. 결과의 자료 출처·분할·선택 정책·측정 범위를 함께 확인합니다.

| 단계 | 내용 |
| :---: | :--- |
| **입력** | 쓰레기 영상·라벨·모델·선택한 차수 설정 |
| **처리** | 자료 준비·모델/영상 처리·평가 또는 상태 표시 |
| **출력** | 탐지 후보·평가 지표·화면·보고서 |

### LEVEL 3 · 결과와 실패를 확인하기

**precision·recall·mAP와 입력 데이터·분할·정책 선택 단계를 함께 읽습니다.**

객체 탐지, 영상 사건 후보, 실제 투기 행위 판단은 다른 평가 대상입니다. 목표 90%와 완료된 시험 성적을 구분합니다.

| 상황 | 확인할 내용 |
| :--- | :--- |
| **학습 또는 화면이 시작되지 않음** | 해당 차수 환경·모델·데이터·설정 경로를 확인합니다.<br>화면 전용 차수는 학습 코드의 대체물이 아닙니다. |
| **원본 계약 검사 실패** | 원래 코드·설정·자료 해시를 대조합니다.<br>현재 해시로 기준을 바꿔 우회하지 않습니다. |
| **지표 해석이 어려움** | 검증으로 선택한 정책과 고정 테스트, 기존 시험과 새 출처 외부 시험을 구분합니다. |

### LEVEL 3 · 실행 전 대조할 차수 조건

**도커 실험의 앱과 설정을 보관합니다.**

폴더 이름만으로 정확한 차수나 시간 순서를 확정하지 않습니다. 비교는 동일 상대 경로 기준이며 용도와 위치가 달라 대부분 추가·삭제로 나타날 수 있습니다.

[자료 폴더](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98) · [직전 비교·자료 범위](../comparisons/docker-to-3.md) · [이 차수의 원래 전체 상세](#user-content-reading-level-5)


</details>

<details>
<summary><strong>LEVEL 4 · Advanced — 구현·설계·실패 처리</strong></summary>

<a id="reading-level-4"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## LEVEL 4 - Advanced

### LEVEL 4 · 설계 의도와 검토 경계

**도커 실험의 앱과 설정을 보관합니다.**

폴더 이름만으로 정확한 차수나 시간 순서를 확정하지 않습니다. 비교는 동일 상대 경로 기준이며 용도와 위치가 달라 대부분 추가·삭제로 나타날 수 있습니다.

도커 실험의 앱과 설정을 보관합니다. 폴더 이름만으로 정확한 차수나 시간 순서를 확정하지 않습니다. 비교는 동일 상대 경로 기준이며 용도와 위치가 달라 대부분 추가·삭제로 나타날 수 있습니다.

### LEVEL 4 · 이 차수 구현의 실제 근거

**파일:** [3차실험/trash_round3/app/data_pipeline.py](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/data_pipeline.py)

**원문에 정의된 역할·구성:** Round 3: fixed photo identities, original-resolution inputs, new labelled data.

**파일:** [3차실험/trash_round3/app/inference.py](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/inference.py)

**원문에 정의된 역할·구성:** Identical full-image / overlapping-tile inference for evaluation and the app.

**파일:** [3차실험/trash_round3/app/train_round3.py](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/train_round3.py)

**원문에 정의된 역할·구성:** New architectures, dataset expansion, focused refinement, validation-only selection.

**파일:** [불법투기탐지/illegal_dumping_detector.ipynb](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/%EB%B6%88%EB%B2%95%ED%88%AC%EA%B8%B0%ED%83%90%EC%A7%80/illegal_dumping_detector.ipynb)

**원문에 정의된 역할·구성:** 노트북 31개 셀

**파일:** [3차실험/trash_round3/app/backend.py](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/backend.py)

**원문에 정의된 역할·구성:** Docker worker. All paths are rooted in the existing PBL directory.

**파일:** [3차실험/trash_round3/app/detector.py](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/detector.py)

**원문에 정의된 역할·구성:** Conservative stationary-object event candidates, not legal determinations.

**파일:** [3차실험/trash_round3/app/launcher.py](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/launcher.py)

**원문에 정의된 역할·구성:** Windows executable: local UI + Docker GPU worker (no Python install needed).

**파일:** [3차실험/trash_round3/app/make_report.py](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/make_report.py)

**원문에 정의된 역할·구성:** Run in Docker after round 2 completes. Offline Korean Bold report, honest target status.

**파일:** [3차실험/trash_round3/data/taco/demo.ipynb](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/demo.ipynb)

**원문에 정의된 역할·구성:** 노트북 16개 셀


| 단계 | 내용 |
| :---: | :--- |
| **입력** | 쓰레기 영상·라벨·모델·선택한 차수 설정 |
| **처리** | 자료 준비·모델/영상 처리·평가 또는 상태 표시 |
| **출력** | 탐지 후보·평가 지표·화면·보고서 |

### LEVEL 4 · 조건·변경·결과를 함께 검토하기

**선택한 차수의 노트북·requirements·Docker 및 설정을 확인합니다.**

데이터셋·학습 가중치·실행 환경은 공개 코드와 별도일 수 있습니다. 이전 차수의 모델을 요구하는 경로는 해당 모델과 계약이 함께 필요합니다.

단일 노트북은 Jupyter에서 설정·데이터·모델 경로를 확인하고 셀 순서를 따릅니다. 모듈화된 차수는 해당 폴더 README의 실행 진입 점과 동결 조건을 따릅니다.

보고서·운영 기록만 있는 묶음은 읽기 자료로 사용합니다.

#### LEVEL 4 · 이 보관본의 의존성 목록

[3차실험/trash_round3/app/requirements-docker.txt](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/requirements-docker.txt)의 실제 항목입니다.

외부 실행 도구와 GPU 드라이버는 별도로 준비합니다.

```text
ultralytics==8.4.160
opencv-python==4.14.0.94
imageio-ffmpeg==0.6.0
requests
PyYAML
matplotlib
```

#### LEVEL 4 · 소스에서 제공하는 CLI 옵션

**진입 소스:** [launcher.py](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/launcher.py)

**정의된 옵션 이름:** `--no-browser`, `--port`, `--self-test`

**진입 소스:** [download.py](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/download.py)

**정의된 옵션 이름:** `--dataset_path`

**진입 소스:** [detector.py](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/detector.py)

**정의된 옵션 이름:** `--model`, `--dataset`, `--round`, `--lrate`, `--use_aug`, `--use_transplants`, `--class_map`

**진입 소스:** [split_dataset.py](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/split_dataset.py)

**정의된 옵션 이름:** `--dataset_dir`, `--test_percentage`, `--val_percentage`, `--nr_trials`


각 옵션의 기본 값·필수값·부작용은 해당 main과 인자 정의를 함께 확인합니다.


<details>
<summary><strong>함수 역할·기본값·입력 거부 조건의 세부 참조</strong></summary>

다음 항목은 이 자료의 Python 소스에 명시된 선언입니다. 전체 분기와 호출 순서는 각 행의 코드 위치에서 이어서 읽을 수 있습니다.

#### LEVEL 4 · [3차실험/trash_round3/app/backend.py](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/backend.py)


| 설정·옵션 | 코드의 선언 |
| :---: | :--- |
| [`ROOT`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/backend.py#L6) | `정의=BASE / 'trash_round3'` |
| [`APP`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/backend.py#L7) | `정의=ROOT / 'app'` |
| [`STATE`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/backend.py#L8) | `정의=APP / 'state'` |
| [`JOBS`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/backend.py#L9) | `정의=STATE / 'jobs'` |
| [`VIDEO_EXT`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/backend.py#L10) | `정의={'.mp4', '.avi', '.mov', '.mkv', '.m4v'}` |

**거부 조건:** [`not any(p.is_relative_to(r.resolve()) for r in [ROOT/'videos',APP/'uploads'])`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/backend.py#L52)

**오류 메시지:** 허용된 영상 폴더가 아닙니다.

**거부 조건:** [`not p.is_file() or p.suffix.lower() not in VIDEO_EXT`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/backend.py#L54)

**오류 메시지:** 영상 파일이 없습니다.

**거부 조건:** [`p.stat().st_size == 0`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/backend.py#L60)

**오류 메시지:** 0바이트 파일입니다. 원본 영상을 다시 복사하세요.

**거부 조건:** [`kind == 'improve' and (ROOT/'experiment_plan.json').exists()`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/backend.py#L77)

**오류 메시지:** 이미 시작한 3차 실험입니다. 중복 학습 대신 현재 작업을 확인하세요.

**거부 조건:** [`kind not in ['improve','detect']`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/backend.py#L80)

**오류 메시지:** 지원하지 않는 작업

**거부 조건:** [`not ok or frame is None`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/backend.py#L65)

**오류 메시지:** 첫 프레임을 읽을 수 없습니다. 복사 완료 여부와 코덱/파일 손상을 확인하세요.

**거부 조건:** [`not math.isfinite(fps) or fps &lt;= 0`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/backend.py#L66)

**오류 메시지:** 유효한 FPS가 없습니다. 영상을 재인코딩하세요.

**거부 조건:** [`any(j.get('state') in ['queued','running'] for j in status()['jobs'])`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/backend.py#L83)

**오류 메시지:** 진행 중인 작업이 있습니다. 완료 후 실행하세요.

**거부 조건:** [`not all(c.isalnum() or c=='_' for c in args['job'])`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/backend.py#L118)

**오류 메시지:** 잘못된 작업 ID


#### LEVEL 4 · [3차실험/trash_round3/app/data_pipeline.py](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/data_pipeline.py)


| 설정·옵션 | 코드의 선언 |
| :---: | :--- |
| [`REF`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/data_pipeline.py#L9) | `정의=ROOT/'data/reference'` |
| [`FULL`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/data_pipeline.py#L10) | `정의=ROOT/'data/full'` |
| [`SEED`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/data_pipeline.py#L11) | `정의=20261013` |

#### LEVEL 4 · [3차실험/trash_round3/app/detector.py](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/detector.py)


**거부 조건:** [`not any(weights.is_relative_to(r.resolve()) for r in [ROOT/'runs']) or not weights.is_file() or weights.suffix!='.pt'`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/detector.py#L60)

**오류 메시지:** 학습된 best.pt를 선택하세요.

**거부 조건:** [`not(0&lt;=seconds&lt;=86400 and 1&lt;=abandon&lt;=600 and 0&lt;=leave&lt;=120 and .01&lt;=conf&lt;=1 and 0&lt;=baseline&lt;=60)`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/detector.py#L63)

**오류 메시지:** 탐지 설정 범위 오류

**거부 조건:** [`any(len(m.names)!=1 or m.names[0]!='trash' for m in trash)`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/detector.py#L73)

**오류 메시지:** 1-class trash 학습 모델이 아닙니다.

**거부 조건:** [`total&lt;=0`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/detector.py#L77)

**오류 메시지:** 처리할 프레임이 없습니다.

**거부 조건:** [`len(roi)&lt;3 or any(len(v)!=2 or not all(isinstance(x,(int,float)) and math.isfinite(x) and 0&lt;=x&lt;=1 for x in v) for v in roi)`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/detector.py#L66)

**오류 메시지:** 구역은 0~1 좌표의 다각형이어야 합니다.


#### LEVEL 4 · [3차실험/trash_round3/app/launcher.py](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/launcher.py)


**설정·옵션:** [`--no-browser`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/launcher.py#L132)

**코드의 선언:** `action='store_true'`

**설정·옵션:** [`--port`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/launcher.py#L132)

**코드의 선언:** `type=int; default=0`

**설정·옵션:** [`--self-test`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/launcher.py#L133)

**코드의 선언:** `action='store_true'`

**설정·옵션:** [`CONTAINER`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/launcher.py#L7)

**코드의 선언:** `정의='2026-2'`

**설정·옵션:** [`ASSETS`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/launcher.py#L9)

**코드의 선언:** `정의=Path(getattr(sys,'_MEIPASS',Path(__file__).resolve().parent))`

**설정·옵션:** [`CACHE`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/launcher.py#L11)

**코드의 선언:** `정의=Path(os.environ.get('LOCALAPPDATA',tempfile.gettempdir()))/'TrashDetector3'`

**설정·옵션:** [`DOCKER`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/launcher.py#L13)

**코드의 선언:** `정의='docker'`

**설정·옵션:** [`FLAGS`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/launcher.py#L14)

**코드의 선언:** `정의=subprocess.CREATE_NO_WINDOW if os.name=='nt' else 0`


**거부 조건:** [`'..' in p.parts or not p.is_relative_to(PurePosixPath(REMOTE+'/results'))`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/launcher.py#L58)

**오류 메시지:** 잘못된 결과 경로

**거부 조건:** [`not 0&lt;length&lt;1024*1024`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/launcher.py#L121)

**오류 메시지:** 잘못된 요청 크기

**거부 조건:** [`ext not in {'.mp4','.avi','.mov','.mkv','.m4v'}`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/launcher.py#L108)

**오류 메시지:** 지원하지 않는 영상 확장자

**거부 조건:** [`not 0&lt;length&lt;=4*1024**3`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/launcher.py#L109)

**오류 메시지:** 파일 크기는 0 초과 4GB 이하이어야 합니다.

**거부 조건:** [`not chunk`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/launcher.py#L116)

**오류 메시지:** 영상 업로드가 중단되었습니다.


#### LEVEL 4 · [3차실험/trash_round3/app/make_report.py](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/make_report.py)


| 설정·옵션 | 코드의 선언 |
| :---: | :--- |
| [`APP`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/make_report.py#L10) | `정의=Path(__file__).resolve().parent` |
| [`OUT`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/make_report.py#L11) | `정의=ROOT/'report'` |

#### LEVEL 4 · [3차실험/trash_round3/data/taco/detector/detector.py](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/detector.py)


**설정·옵션:** [`command`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/detector.py#L201)

**코드의 선언:** `help="Opt: 'train', 'evaluate', 'test'"`

**설정·옵션:** [`--model`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/detector.py#L202)

**코드의 선언:** `required=True; help="Path to weights .h5 file or 'coco'"`

**설정·옵션:** [`--dataset`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/detector.py#L203)

**코드의 선언:** `required=True; help='Directory of the dataset'`

**설정·옵션:** [`--round`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/detector.py#L204)

**코드의 선언:** `required=True; type=int; help='Split number'`

**설정·옵션:** [`--lrate`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/detector.py#L205)

**코드의 선언:** `required=False; default=0.001; type=float; help='learning rate'`

**설정·옵션:** [`--use_aug`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/detector.py#L206)

**코드의 선언:** `action='store_true'`

**설정·옵션:** [`--use_transplants`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/detector.py#L208)

**코드의 선언:** `required=False; default=None; help='Path to transplanted dataset'`

**설정·옵션:** [`--class_map`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/detector.py#L209)

**코드의 선언:** `required=True; help=' Target classes'`

**설정·옵션:** [`ROOT_DIR`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/detector.py#L60)

**코드의 선언:** `정의=os.path.abspath("./models")`

**설정·옵션:** [`COCO_MODEL_PATH`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/detector.py#L63)

**코드의 선언:** `정의=os.path.join(ROOT_DIR, "mask_rcnn_coco.h5")`

**설정·옵션:** [`DEFAULT_LOGS_DIR`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/detector.py#L66)

**코드의 선언:** `정의=os.path.join(ROOT_DIR, "logs")`


#### LEVEL 4 · [3차실험/trash_round3/data/taco/detector/split_dataset.py](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/split_dataset.py)


**설정·옵션:** [`--dataset_dir`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/split_dataset.py#L10)

**코드의 선언:** `required=True; help='Path to dataset annotations'`

**설정·옵션:** [`--test_percentage`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/split_dataset.py#L11)

**코드의 선언:** `type=int; default=10; required=False; help='Percentage of images used for the testing set'`

**설정·옵션:** [`--val_percentage`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/split_dataset.py#L12)

**코드의 선언:** `type=int; default=10; required=False; help='Percentage of images used for the validation set'`

**설정·옵션:** [`--nr_trials`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/split_dataset.py#L13)

**코드의 선언:** `type=int; default=10; required=False; help='Number of splits'`


#### LEVEL 4 · [3차실험/trash_round3/data/taco/detector/visualize.py](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/visualize.py)


| 설정·옵션 | 코드의 선언 |
| :---: | :--- |
| [`ROOT_DIR`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/visualize.py#L25) | `정의=os.path.abspath("../")` |

#### LEVEL 4 · [3차실험/trash_round3/data/taco/download.py](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/download.py)


**설정·옵션:** [`--dataset_path`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/download.py#L15)

**코드의 선언:** `required=False; default='./data/annotations.json'; help='Path to annotations'`


</details>

precision·recall·mAP와 입력 데이터·분할·정책 선택 단계를 함께 읽습니다. 객체 탐지, 영상 사건 후보, 실제 투기 행위 판단은 다른 평가 대상입니다.

목표 90%와 완료된 시험 성적을 구분합니다.

| 상황 | 확인할 내용 |
| :--- | :--- |
| **학습 또는 화면이 시작되지 않음** | 해당 차수 환경·모델·데이터·설정 경로를 확인합니다.<br>화면 전용 차수는 학습 코드의 대체물이 아닙니다. |
| **원본 계약 검사 실패** | 원래 코드·설정·자료 해시를 대조합니다.<br>현재 해시로 기준을 바꿔 우회하지 않습니다. |
| **지표 해석이 어려움** | 검증으로 선택한 정책과 고정 테스트, 기존 시험과 새 출처 외부 시험을 구분합니다. |

### LEVEL 4 · 재현과 전체 비교

1.

이 묶음이 학습·추론·화면·보고서 중 무엇을 제공하는지 아래 고유 내용을 확인합니다.
2. 실제 데이터·모델·동결 설정과 보존 소스의 대응을 확인합니다.
3. 해당 차수의 실행 안내에 따라 처리하거나 이미 생성된 결과를 읽습니다.
4. 결과의 자료 출처·분할·선택 정책·측정 범위를 함께 확인합니다.

위 구성요소의 입력·출력과 실패 조건을 같은 차수 소스에 연결해 검토합니다. 전체 비교는 추가·수정·삭제와 원래 보관 범위를 구분하는 근거입니다.

[자료 폴더](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98) · [직전 비교·자료 범위](../comparisons/docker-to-3.md) · [이 차수의 원래 전체 상세](#user-content-reading-level-5)

</details>

<details>
<summary><strong>LEVEL 5 · Expert — 근거·프로토콜·한계 검토</strong></summary>

<a id="reading-level-5"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## LEVEL 5 - Expert

기존의 전체 설명·표·코드·함수 참조·파일별 비교는 아래에 그대로 이어집니다. [자료 폴더](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98) · [직전 비교·자료 범위](../comparisons/docker-to-3.md) · [이 차수의 원래 전체 상세](#user-content-reading-level-5)
<!-- reading-levels:end -->


[프로젝트](../../README.md) · [전체 차수](../REVISION_INDEX.md) · [원본 자료](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98)

<a name="-목적과-이-차수의-역할"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 목적과 이 차수의 역할

**도커 실험의 앱과 설정을 보관합니다.**

폴더 이름만으로 정확한 차수나 시간 순서를 확정하지 않습니다. 비교는 동일 상대 경로 기준이며 용도와 위치가 달라 대부분 추가·삭제로 나타날 수 있습니다.

<a name="features"></a>

<a name="-핵심-기능과-보존-범위"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 핵심 기능과 보존 범위

**항목:** 1

**이 차수에서 확인할 내용:** 도커 실험의 앱과 설정을 보관합니다. 폴더 이름만으로 정확한 차수나 시간 순서를 확정하지 않습니다. 비교는 동일 상대 경로 기준이며 용도와 위치가 달라 대부분 추가·삭제로 나타날 수 있습니다.


<a name="-입력처리출력"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 입력·처리·출력

| 단계 | 내용 |
| :---: | :--- |
| **입력** | 쓰레기 영상·라벨·모델·선택한 차수 설정 |
| **처리** | 자료 준비·모델/영상 처리·평가 또는 상태 표시 |
| **출력** | 탐지 후보·평가 지표·화면·보고서 |

<a name="usage"></a>

<a name="️-화면과-사용-흐름"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 화면과 사용 흐름

1.

이 묶음이 학습·추론·화면·보고서 중 무엇을 제공하는지 아래 고유 내용을 확인합니다.
2. 실제 데이터·모델·동결 설정과 보존 소스의 대응을 확인합니다.
3. 해당 차수의 실행 안내에 따라 처리하거나 이미 생성된 결과를 읽습니다.
4. 결과의 자료 출처·분할·선택 정책·측정 범위를 함께 확인합니다.

<a name="structure"></a>

<a name="-실제-자료-구성"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 실제 자료 구성

| 경로 | 자료 종류 |
| :---: | :--- |
| **[3차실험/](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98)** | 하위 자료 폴더 |
| **[불법투기탐지/](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/%EB%B6%88%EB%B2%95%ED%88%AC%EA%B8%B0%ED%83%90%EC%A7%80)** | 하위 자료 폴더 |
| **[README.md](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/README.md)** | MD 파일 |

<a name="-주요-모듈과-코드-읽기"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 주요 모듈과 코드 읽기

**파일:** [3차실험/trash_round3/app/data_pipeline.py](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/data_pipeline.py)

**원문에 정의된 역할·구성:** Round 3: fixed photo identities, original-resolution inputs, new labelled data.

**파일:** [3차실험/trash_round3/app/inference.py](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/inference.py)

**원문에 정의된 역할·구성:** Identical full-image / overlapping-tile inference for evaluation and the app.

**파일:** [3차실험/trash_round3/app/train_round3.py](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/train_round3.py)

**원문에 정의된 역할·구성:** New architectures, dataset expansion, focused refinement, validation-only selection.

**파일:** [불법투기탐지/illegal_dumping_detector.ipynb](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/%EB%B6%88%EB%B2%95%ED%88%AC%EA%B8%B0%ED%83%90%EC%A7%80/illegal_dumping_detector.ipynb)

**원문에 정의된 역할·구성:** 노트북 31개 셀

**파일:** [3차실험/trash_round3/app/backend.py](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/backend.py)

**원문에 정의된 역할·구성:** Docker worker. All paths are rooted in the existing PBL directory.

**파일:** [3차실험/trash_round3/app/detector.py](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/detector.py)

**원문에 정의된 역할·구성:** Conservative stationary-object event candidates, not legal determinations.

**파일:** [3차실험/trash_round3/app/launcher.py](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/launcher.py)

**원문에 정의된 역할·구성:** Windows executable: local UI + Docker GPU worker (no Python install needed).

**파일:** [3차실험/trash_round3/app/make_report.py](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/make_report.py)

**원문에 정의된 역할·구성:** Run in Docker after round 2 completes. Offline Korean Bold report, honest target status.

**파일:** [3차실험/trash_round3/data/taco/demo.ipynb](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/demo.ipynb)

**원문에 정의된 역할·구성:** 노트북 16개 셀


<a name="setup"></a>

<a name="-설치-환경과-실행사용법"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 설치 환경과 실행·사용법

**선택한 차수의 노트북·requirements·Docker 및 설정을 확인합니다.**

데이터셋·학습 가중치·실행 환경은 공개 코드와 별도일 수 있습니다. 이전 차수의 모델을 요구하는 경로는 해당 모델과 계약이 함께 필요합니다.

단일 노트북은 Jupyter에서 설정·데이터·모델 경로를 확인하고 셀 순서를 따릅니다. 모듈화된 차수는 해당 폴더 README의 실행 진입 점과 동결 조건을 따릅니다.

보고서·운영 기록만 있는 묶음은 읽기 자료로 사용합니다.

<a name="-이-보관본의-의존성-목록"></a>

### 이 보관본의 의존성 목록

[3차실험/trash_round3/app/requirements-docker.txt](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/requirements-docker.txt)의 실제 항목입니다.

외부 실행 도구와 GPU 드라이버는 별도로 준비합니다.

```text
ultralytics==8.4.160
opencv-python==4.14.0.94
imageio-ffmpeg==0.6.0
requests
PyYAML
matplotlib
```

<a name="️-소스에서-제공하는-cli-옵션"></a>

### 소스에서 제공하는 CLI 옵션

**진입 소스:** [launcher.py](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/launcher.py)

**정의된 옵션 이름:** `--no-browser`, `--port`, `--self-test`

**진입 소스:** [download.py](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/download.py)

**정의된 옵션 이름:** `--dataset_path`

**진입 소스:** [detector.py](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/detector.py)

**정의된 옵션 이름:** `--model`, `--dataset`, `--round`, `--lrate`, `--use_aug`, `--use_transplants`, `--class_map`

**진입 소스:** [split_dataset.py](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/split_dataset.py)

**정의된 옵션 이름:** `--dataset_dir`, `--test_percentage`, `--val_percentage`, `--nr_trials`


각 옵션의 기본 값·필수값·부작용은 해당 main과 인자 정의를 함께 확인합니다.


<details>
<summary><strong>함수 역할·기본값·입력 거부 조건의 세부 참조</strong></summary>

다음 항목은 이 자료의 Python 소스에 명시된 선언입니다. 전체 분기와 호출 순서는 각 행의 코드 위치에서 이어서 읽을 수 있습니다.

### [3차실험/trash_round3/app/backend.py](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/backend.py)


| 설정·옵션 | 코드의 선언 |
| :---: | :--- |
| [`ROOT`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/backend.py#L6) | `정의=BASE / 'trash_round3'` |
| [`APP`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/backend.py#L7) | `정의=ROOT / 'app'` |
| [`STATE`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/backend.py#L8) | `정의=APP / 'state'` |
| [`JOBS`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/backend.py#L9) | `정의=STATE / 'jobs'` |
| [`VIDEO_EXT`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/backend.py#L10) | `정의={'.mp4', '.avi', '.mov', '.mkv', '.m4v'}` |

**거부 조건:** [`not any(p.is_relative_to(r.resolve()) for r in [ROOT/'videos',APP/'uploads'])`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/backend.py#L52)

**오류 메시지:** 허용된 영상 폴더가 아닙니다.

**거부 조건:** [`not p.is_file() or p.suffix.lower() not in VIDEO_EXT`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/backend.py#L54)

**오류 메시지:** 영상 파일이 없습니다.

**거부 조건:** [`p.stat().st_size == 0`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/backend.py#L60)

**오류 메시지:** 0바이트 파일입니다. 원본 영상을 다시 복사하세요.

**거부 조건:** [`kind == 'improve' and (ROOT/'experiment_plan.json').exists()`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/backend.py#L77)

**오류 메시지:** 이미 시작한 3차 실험입니다. 중복 학습 대신 현재 작업을 확인하세요.

**거부 조건:** [`kind not in ['improve','detect']`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/backend.py#L80)

**오류 메시지:** 지원하지 않는 작업

**거부 조건:** [`not ok or frame is None`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/backend.py#L65)

**오류 메시지:** 첫 프레임을 읽을 수 없습니다. 복사 완료 여부와 코덱/파일 손상을 확인하세요.

**거부 조건:** [`not math.isfinite(fps) or fps &lt;= 0`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/backend.py#L66)

**오류 메시지:** 유효한 FPS가 없습니다. 영상을 재인코딩하세요.

**거부 조건:** [`any(j.get('state') in ['queued','running'] for j in status()['jobs'])`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/backend.py#L83)

**오류 메시지:** 진행 중인 작업이 있습니다. 완료 후 실행하세요.

**거부 조건:** [`not all(c.isalnum() or c=='_' for c in args['job'])`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/backend.py#L118)

**오류 메시지:** 잘못된 작업 ID


### [3차실험/trash_round3/app/data_pipeline.py](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/data_pipeline.py)


| 설정·옵션 | 코드의 선언 |
| :---: | :--- |
| [`REF`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/data_pipeline.py#L9) | `정의=ROOT/'data/reference'` |
| [`FULL`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/data_pipeline.py#L10) | `정의=ROOT/'data/full'` |
| [`SEED`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/data_pipeline.py#L11) | `정의=20261013` |

### [3차실험/trash_round3/app/detector.py](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/detector.py)


**거부 조건:** [`not any(weights.is_relative_to(r.resolve()) for r in [ROOT/'runs']) or not weights.is_file() or weights.suffix!='.pt'`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/detector.py#L60)

**오류 메시지:** 학습된 best.pt를 선택하세요.

**거부 조건:** [`not(0&lt;=seconds&lt;=86400 and 1&lt;=abandon&lt;=600 and 0&lt;=leave&lt;=120 and .01&lt;=conf&lt;=1 and 0&lt;=baseline&lt;=60)`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/detector.py#L63)

**오류 메시지:** 탐지 설정 범위 오류

**거부 조건:** [`any(len(m.names)!=1 or m.names[0]!='trash' for m in trash)`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/detector.py#L73)

**오류 메시지:** 1-class trash 학습 모델이 아닙니다.

**거부 조건:** [`total&lt;=0`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/detector.py#L77)

**오류 메시지:** 처리할 프레임이 없습니다.

**거부 조건:** [`len(roi)&lt;3 or any(len(v)!=2 or not all(isinstance(x,(int,float)) and math.isfinite(x) and 0&lt;=x&lt;=1 for x in v) for v in roi)`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/detector.py#L66)

**오류 메시지:** 구역은 0~1 좌표의 다각형이어야 합니다.


### [3차실험/trash_round3/app/launcher.py](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/launcher.py)


**설정·옵션:** [`--no-browser`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/launcher.py#L132)

**코드의 선언:** `action='store_true'`

**설정·옵션:** [`--port`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/launcher.py#L132)

**코드의 선언:** `type=int; default=0`

**설정·옵션:** [`--self-test`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/launcher.py#L133)

**코드의 선언:** `action='store_true'`

**설정·옵션:** [`CONTAINER`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/launcher.py#L7)

**코드의 선언:** `정의='2026-2'`

**설정·옵션:** [`ASSETS`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/launcher.py#L9)

**코드의 선언:** `정의=Path(getattr(sys,'_MEIPASS',Path(__file__).resolve().parent))`

**설정·옵션:** [`CACHE`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/launcher.py#L11)

**코드의 선언:** `정의=Path(os.environ.get('LOCALAPPDATA',tempfile.gettempdir()))/'TrashDetector3'`

**설정·옵션:** [`DOCKER`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/launcher.py#L13)

**코드의 선언:** `정의='docker'`

**설정·옵션:** [`FLAGS`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/launcher.py#L14)

**코드의 선언:** `정의=subprocess.CREATE_NO_WINDOW if os.name=='nt' else 0`


**거부 조건:** [`'..' in p.parts or not p.is_relative_to(PurePosixPath(REMOTE+'/results'))`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/launcher.py#L58)

**오류 메시지:** 잘못된 결과 경로

**거부 조건:** [`not 0&lt;length&lt;1024*1024`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/launcher.py#L121)

**오류 메시지:** 잘못된 요청 크기

**거부 조건:** [`ext not in {'.mp4','.avi','.mov','.mkv','.m4v'}`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/launcher.py#L108)

**오류 메시지:** 지원하지 않는 영상 확장자

**거부 조건:** [`not 0&lt;length&lt;=4*1024**3`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/launcher.py#L109)

**오류 메시지:** 파일 크기는 0 초과 4GB 이하이어야 합니다.

**거부 조건:** [`not chunk`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/launcher.py#L116)

**오류 메시지:** 영상 업로드가 중단되었습니다.


### [3차실험/trash_round3/app/make_report.py](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/make_report.py)


| 설정·옵션 | 코드의 선언 |
| :---: | :--- |
| [`APP`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/make_report.py#L10) | `정의=Path(__file__).resolve().parent` |
| [`OUT`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/app/make_report.py#L11) | `정의=ROOT/'report'` |

### [3차실험/trash_round3/data/taco/detector/detector.py](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/detector.py)


**설정·옵션:** [`command`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/detector.py#L201)

**코드의 선언:** `help="Opt: 'train', 'evaluate', 'test'"`

**설정·옵션:** [`--model`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/detector.py#L202)

**코드의 선언:** `required=True; help="Path to weights .h5 file or 'coco'"`

**설정·옵션:** [`--dataset`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/detector.py#L203)

**코드의 선언:** `required=True; help='Directory of the dataset'`

**설정·옵션:** [`--round`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/detector.py#L204)

**코드의 선언:** `required=True; type=int; help='Split number'`

**설정·옵션:** [`--lrate`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/detector.py#L205)

**코드의 선언:** `required=False; default=0.001; type=float; help='learning rate'`

**설정·옵션:** [`--use_aug`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/detector.py#L206)

**코드의 선언:** `action='store_true'`

**설정·옵션:** [`--use_transplants`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/detector.py#L208)

**코드의 선언:** `required=False; default=None; help='Path to transplanted dataset'`

**설정·옵션:** [`--class_map`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/detector.py#L209)

**코드의 선언:** `required=True; help=' Target classes'`

**설정·옵션:** [`ROOT_DIR`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/detector.py#L60)

**코드의 선언:** `정의=os.path.abspath("./models")`

**설정·옵션:** [`COCO_MODEL_PATH`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/detector.py#L63)

**코드의 선언:** `정의=os.path.join(ROOT_DIR, "mask_rcnn_coco.h5")`

**설정·옵션:** [`DEFAULT_LOGS_DIR`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/detector.py#L66)

**코드의 선언:** `정의=os.path.join(ROOT_DIR, "logs")`


### [3차실험/trash_round3/data/taco/detector/split_dataset.py](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/split_dataset.py)


**설정·옵션:** [`--dataset_dir`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/split_dataset.py#L10)

**코드의 선언:** `required=True; help='Path to dataset annotations'`

**설정·옵션:** [`--test_percentage`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/split_dataset.py#L11)

**코드의 선언:** `type=int; default=10; required=False; help='Percentage of images used for the testing set'`

**설정·옵션:** [`--val_percentage`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/split_dataset.py#L12)

**코드의 선언:** `type=int; default=10; required=False; help='Percentage of images used for the validation set'`

**설정·옵션:** [`--nr_trials`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/split_dataset.py#L13)

**코드의 선언:** `type=int; default=10; required=False; help='Number of splits'`


### [3차실험/trash_round3/data/taco/detector/visualize.py](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/visualize.py)


| 설정·옵션 | 코드의 선언 |
| :---: | :--- |
| [`ROOT_DIR`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/detector/visualize.py#L25) | `정의=os.path.abspath("../")` |

### [3차실험/trash_round3/data/taco/download.py](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/download.py)


**설정·옵션:** [`--dataset_path`](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98/3%EC%B0%A8%EC%8B%A4%ED%97%98/trash_round3/data/taco/download.py#L15)

**코드의 선언:** `required=False; default='./data/annotations.json'; help='Path to annotations'`


</details>

<a name="results"></a>

<a name="-처리-결과와-출력-읽기"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 처리 결과와 출력 읽기

**precision·recall·mAP와 입력 데이터·분할·정책 선택 단계를 함께 읽습니다.**

객체 탐지, 영상 사건 후보, 실제 투기 행위 판단은 다른 평가 대상입니다. 목표 90%와 완료된 시험 성적을 구분합니다.

<a name="️-제약과-문제-해결"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 제약과 문제 해결

| 상황 | 확인할 내용 |
| :--- | :--- |
| **학습 또는 화면이 시작되지 않음** | 해당 차수 환경·모델·데이터·설정 경로를 확인합니다.<br>화면 전용 차수는 학습 코드의 대체물이 아닙니다. |
| **원본 계약 검사 실패** | 원래 코드·설정·자료 해시를 대조합니다.<br>현재 해시로 기준을 바꿔 우회하지 않습니다. |
| **지표 해석이 어려움** | 검증으로 선택한 정책과 고정 테스트, 기존 시험과 새 출처 외부 시험을 구분합니다. |

<a name="changes"></a>

<a name="-직전-자료와-전체-비교"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 직전 자료와 전체 비교

이 자료의 보존 범위와 기준 파일을 연결합니다.

[전체 비교·자료 범위](../comparisons/docker-to-3.md)

추가·수정·삭제, 주석·공백·개행과 바이너리 크기·해시는 연결된 원래 비교 자료에서 확인합니다.

<details>
<summary><strong>파일별 비교·크기·해시 자세히 보기</strong></summary>

[공개 폴더](../../이전%20도커%20실험/) · [최종/3차와 파일 비교](../comparisons/docker-to-3.md)

</details>

[프로젝트](../../README.md) · [전체 차수](../REVISION_INDEX.md) · [원본 자료](../../%EC%9D%B4%EC%A0%84%20%EB%8F%84%EC%BB%A4%20%EC%8B%A4%ED%97%98)

</details>

