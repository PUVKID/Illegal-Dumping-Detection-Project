<!-- ky-reader:start -->
<p><a href="../README.md">프로젝트</a> &nbsp;·&nbsp; <a href="ROUTING-LESSONS.md">한국어</a> &nbsp;·&nbsp; <a href="../en/README.md">English overview</a> &nbsp;·&nbsp; <a href="https://puvkid.github.io/PUVKID/?lang=ko#project=Illegal-Dumping-Detection-Project&amp;view=doc&amp;file=12%EC%B0%A8%2FROUTING-LESSONS.md">웹에서 보기 ↗</a></p>
<p><a href="../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A81.md">레벨 1 · 입문</a> &nbsp;·&nbsp; <a href="../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A82.md">레벨 2 · 초급</a> &nbsp;·&nbsp; <a href="../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A83.md">레벨 3 · 중급</a> &nbsp;·&nbsp; <a href="../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A84.md">레벨 4 · 고급</a> &nbsp;·&nbsp; <a href="../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A85.md">레벨 5 · 전문가</a></p>
<!-- ky-reader:end -->

# 보고서의 결과 정합성과 문서 변환

- **JSON 사전의 저장 순서는 주 평가 계약이 아니다. 주 목표는 historical_taco의 명시적 키로 판정하며 다른 테스트의 위치가 바뀌어도 같은 결과여야한다.**
- **선택한 모델과 테스트의 입력 크기, 신뢰도, NMS, 최대 탐지 수 및 평가기는 동결 설정과 같아야한다. 가중치와 데이터 및 코드의 SHA-256이 다르면 완료 보고서를 만들지 않는다.**
- **완료 epoch와 계획 epoch는 선택된 best checkpoint의 epoch를 뜻하지 않는다. 선택 epoch의 근거가 없으면 미확인으로 표시한다.**
- **실패와 중단 및 오래된 진행 기록은 정상 완료가 아니다. 실제 측정되지 않은 성능과 목표 달성 여부를 만들지 않는다.**
- **Word와 PDF는 같은 원고여야한다. 표와 그래프를 문서 안에 포함하고 CSV와 페이지 PNG는 별도 지원 자료로 구분한다. 변환 뒤 모든 페이지의 글자와 표 및 그림 배치를 확인한다.**
