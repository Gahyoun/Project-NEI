# Type C 인수인계

## 다음 작업자가 열 곳

- [Type C 본문과 차원별 정확해](https://gahyoun.github.io/Project-NEI/typec.html#c-dimension-summary)
- [해석해·검증 묶음과 Jupyter 다운로드](https://gahyoun.github.io/Project-NEI/typec.html#c-research-kit)
- [이전 결과와 보류 자료](https://gahyoun.github.io/Project-NEI/typec-archive.html#ta-review)

두 웹페이지는 같은 기존 로그인 래퍼를 쓴다. 자료가 필요하면 권한이 있는 사용자가 페이지에서 재현 묶음을 내려받는다.

## 원고의 경계

- 여러 차원의 해석해는 본문 앞에 둔다. 닫힌 식, 인증된 대수적 근, 부동소수점으로 찾은 정지점은 각각의 상태를 명시한다.
- 잎 하나를 붙인 고리의 rank 2 인증은 원본 증인이 있는 유한 크기에 적용한다. 초입방체의 닫힌 식은 해당 차원 이상에서 적용한다. 고리와 현의 불안정 길이는 수치 기록이며 전역 최적성이나 극한 지수의 정리로 인용하지 않는다.
- 여러 횡모드의 4차 텐서는 Gram rank 제약과 에너지 전개를 연결한다. 노트북 예제는 기존 좌표를 고정한다. 평면 내 이완을 사용하는 사전 예측과 비교할 때는 Hessian 보정 여부를 먼저 확인한다.
- 주요 결과는 본문에서 바로 보인다. 탐색 결과, 재시작 상세표, 반증 자료는 본문 아래에서 펼치는 보관 페이지로 연결한다. 재시작 종점, 바닥상태, 실제 최적 rank는 서로 다른 관측량이다.
- 도판은 본문에서 최대 3.75인치 폭으로 두고 넓은 화면에서는 그림 옆에 캡션을 놓는다. 캡션은 색·기호의 의미와 관측 결과 위주로 쓴다.

## 재현 순서

1. 로그인 후 재현 묶음을 받아 압축을 푼다. 원본 CSV와 인증기는 `original/`, 검증 가능한 증명 정리본은 `docs/`에 있다.
2. `TypeC_Data_and_Analysis.ipynb`를 실행한다. 원본 CSV와 인증기의 SHA-256을 확인한다. `CERTIFY_SIZES`에서 크기를 선택하면 원본 정수 인증기의 결과를 구간표와 행별로 대조한다. `typec_generated/`에 편집 가능한 CSV 및 `typec_measurements.json`을 출력한다.
3. `TypeC_Figures.ipynb`를 실행한다. 새 JSON이 있으면 읽고, 없으면 묶음의 JSON 또는 노트북의 스냅샷을 쓴다. PNG와 PDF는 `figures/`에 저장된다.
4. 가용 원자료를 확인할 때는 두 노트북의 자료 구분과 README를 먼저 읽는다. 집계값이 있는 실험에는 개별 재시작의 원자료가 포함됐다고 가정하지 않는다.

## 웹 편집과 확인

- 사이트 파일은 `typec.html`, `typec-archive.html`, `search-index.json.enc`이다. 페이지를 편집할 때는 암호화된 본문을 편집용 복사본에서 열고, 본문과 해당 검색 색인을 함께 갱신한다. 로그인 래퍼를 보존하고 새 nonce로 암호화한다. 암호화 규격은 HTML의 `nei-p` 페이로드와 브라우저 로그인 스크립트에서 확인할 수 있다.
- 검색 색인은 12바이트 nonce 다음에 AES-GCM 암호문이 붙는다. 복호화한 JSON 배열에서 `path`, `title`, `heading`, `anchor`, `excerpt`, `text`를 사용한다. Type C 및 보관 페이지의 대상 레코드만 수정한다.
- 하단의 `#c-archive-entry`는 기본으로 접혀 있다. 현재 결과와 다운로드는 본문 앵커를 사용하고, 과거 분석의 상세 항목은 `typec-archive.html#...`로 연결한다. 보관 페이지에 해시로 진입하면 상위 접기 항목이 열린다.
- 입력 자료와 비밀번호를 별도 원문 파일로 공개 커밋하지 않는다. 로그인 래퍼 안의 다운로드를 변경한 뒤 두 페이지와 검색 색인의 SHA-256을 배포 URL과 비교한다. 웹에서 본문 링크, 하단 펼치기, 보관 항목 링크, 다운로드 이름을 확인한다.

## 이력의 기준점

`9b0088c`는 축약 전 정리판, `a816b2d`는 확장한 실측망 비교, `5bf0a40`은 여러 차원의 정확해를 앞에 놓은 원고판, `95465eb`은 별도 보관 페이지를 둔 판이다. 이후 커밋에서는 재현 묶음의 링크와 해석 요약을 확인한다.

## 다운로드 확인값

- `TypeC_Data_and_Analysis.ipynb` SHA-256 `797bf7d9c8d2d47457f67057c701dd82e19e6e2f74cfcff6f1dc714aa83a96ec`
- `TypeC_Figures.ipynb` SHA-256 `016d9d7bbbce44d3e715099141ce41646159fa3d3f3a34ef8df95dc26d3bf1c2`
- `TypeC_Research_Kit.zip` SHA-256 `7d67adbf3e4b111eba9ff9a7a94d528ed94b8b8648452feb7d5acd1fe13a40ab`
