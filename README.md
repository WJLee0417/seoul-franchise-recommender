<h1 align="center">서울 상권 기반 프랜차이즈 추천</h1>

<p align="center">
  <a href="#원본-데이터-검증">검증 결과</a>　·　<a href="#데이터-설계">데이터 설계</a>　·　<a href="#합성-데이터-추천-예시">추천 예시</a>　·　<a href="#데모-실행">데모 실행</a>
</p>

[![이태원 관광특구 기준 서울 유사 상권 5곳. 선정릉역, 방학역 1번, 영락고등학교, 개봉1동주민센터, 등촌1동주민센터 순입니다.](docs/images/seoul.png)](docs/images/seoul.png)

**이태원 관광특구와 특성이 비슷한 서울 상권은 어디일까?**

서울 상권 1,650곳의 프로젝트 자료에서 이태원 관광특구를 기준으로 나머지 1,649곳을 비교했습니다. 인구·소득·지출 등 12개 특성으로 계산한 코사인 유사도는 **선정릉역**이 가장 높았습니다. 지도에 표시한 직선거리는 순위 계산에서 제외했습니다.

> 상위 5곳의 유사도는 소수점 여섯 자리로 반올림하면 모두 `1.000000`입니다. 특성을 표준화하지 않아 지출액처럼 단위가 큰 값의 영향이 큽니다. 이 순위는 보관 자료로 다시 계산한 탐색 예시입니다.

<details>
<summary><b>지도 데이터와 계산 방법</b></summary>

| 순위 | 상권명 | 자치구 | 이태원 관광특구와의 직선거리 |
| ---: | --- | --- | ---: |
| 1 | 선정릉역 | 강남구 | 5.2 km |
| 2 | 방학역 1번 | 도봉구 | 15.5 km |
| 3 | 영락고등학교 | 관악구 | 8.2 km |
| 4 | 개봉1동주민센터 | 구로구 | 13.1 km |
| 5 | 등촌1동주민센터 | 강서구 | 12.2 km |

- **입력**　대학 프로젝트에서 보관한 서울 상권 통합표와 영역 자료의 상권 코드·좌표 1,650쌍을 대조했습니다. 기준 상권 코드는 `3001491`입니다.
- **계산**　[추천 노트북](notebooks/franchise_recommendation.ipynb)과 같은 12개 열을 사용했습니다. 영역 면적, 집객시설 수, 아파트 단지 수, 남녀 직장인구, 총상주인구, 남녀 유동인구, 월평균 소득, 소득 구간, 지출 총액, 점포 수입니다. 결측값을 0으로 대체하고 반올림 전 유사도 순으로 정렬했습니다.
- **위치**　상권별 대표 좌표(`EPSG:5181`) 간 직선거리를 구하고, 배경지도에 맞게 좌표를 변환했습니다. 작은 점은 상권 위치이며 상권 경계를 나타내지 않습니다.
- **상권 자료**　서울신용보증재단 · 서울 열린데이터광장 [서울시 상권분석서비스(영역-상권)](https://data.seoul.go.kr/dataList/OA-15560/S/1/datasetView.do) · 공공누리 제1유형 · 좌표 가공 및 시각화
- **배경지도**　[OpenFreeMap](https://openfreemap.org/) · [© OpenMapTiles](https://www.openmaptiles.org/) · [© OpenStreetMap contributors](https://www.openstreetmap.org/copyright)

</details>

## 프로젝트 개요

서울시 상권분석서비스의 지역별 매출과 공정거래위원회 가맹사업 정보의 브랜드별 비용을 공통 업종 코드로 연결했습니다. 유사 상권 5곳의 매출을 합산해 업종을 고르고, 수익성과 초기 비용 등을 반영해 브랜드를 정렬합니다.

- **2023.11 ~ 2023.12**　대학 데이터베이스 팀 프로젝트 · 4명 · 관계형 데이터 모델과 추천 로직 구현
- **2026.10**　후속 검증 · 상권·매출·점포 원본의 정제 결과와 재실행 전후의 차이 확인

`Python`　`SQL`　`MySQL`　`Docker Compose`　`Jupyter`　`scikit-learn`

## 원본 데이터 검증

[![MySQL에서 원본 584,385행과 정제 결과를 대조했습니다. 검토 대상은 25,434행이며 재실행 시 추가·변경은 0건입니다.](docs/images/quality.svg)](docs/v2/phase3-4-4-p0-mysql-quality-validation.md)

원본 3개 배치의 각 행이 정제 테이블에 한 번씩 저장됐는지 확인했습니다. 동일한 정책으로 다시 처리한 뒤에도 행 ID, 결과 해시, 기록 시각이 모두 일치했습니다.

[MySQL 검증 기록](docs/v2/phase3-4-4-p0-mysql-quality-validation.md) · [정제 코드](src/franchise_dw/transform_p0_quality.py) · [행별 대조](scripts/verify_p0_quality_mysql.py) · [SQL 교차 검증](scripts/verify_p0_quality_sql.py)

<details>
<summary><b>상권·매출·점포별 검증 결과</b></summary>

| 원본 배치 | 원본 행 | 정제 행 | 검토 필요 | 재실행 추가·변경 |
| --- | ---: | ---: | ---: | ---: |
| 상권 · AREA | 1,650 | 1,650 | 1,650 | 0 |
| 매출 · SALES | 125,692 | 125,692 | 4 | 0 |
| 점포 · STORE | 457,043 | 457,043 | 23,780 | 0 |
| **합계** | **584,385** | **584,385** | **25,434** | **0** |

- **판정 분포**　`ACCEPT` 435,364행 · `WARN` 123,587행 · `REVIEW` 25,434행 · `REJECT` 0행
- **검토 사례**　상권 1,650행은 정보가 어느 시점에 유효한지 확인할 수 없어 모두 `REVIEW`로 분류했습니다.
- **검증 범위**　원본과 정제 결과의 대응 관계, 저장값, 재실행 시 변경 여부를 확인했습니다. 추천 순위의 정확도는 평가하지 않았습니다.

</details>

## 데이터 설계

### 원본부터 검토까지

```mermaid
flowchart LR
    A["원본 보관 · SRC"] --> B["정규화 및 품질 판정"]
    B --> C["정제 결과 · STG"]
    C --> D["검토용 뷰"]
    A -.-> E["원본과 결과 전수 대조"]
    C -.-> E
```

- **누락·중복 확인**　전체 행 수가 같아도 한 행이 빠지고 다른 행이 중복될 수 있습니다. 원본 행의 식별자와 정제 테이블의 기본키를 대조하고, 별도 SQL로 기간·주요 지표·원문 해시를 확인했습니다.
- **검토 대상 보존**　검토가 필요한 행도 정제 테이블에 보존했습니다. `V_P0_QUALITY_QUARANTINE` 뷰에서 해당 행만 따로 조회할 수 있습니다.

### 상권과 브랜드를 연결하는 방법

한 업종에 여러 브랜드가 있으면 매출과 브랜드를 먼저 조인할 때 같은 매출이 반복될 수 있습니다. 추천 노트북에서는 `상권정보`에서 고른 상권 코드로 `점포`를 조회하고 업종별 매출을 먼저 합산합니다. 그다음 매출 1위 업종의 코드로 `프랜차이즈` 테이블에서 후보를 가져옵니다.

[데이터 모델](docs/data-model.md) · [MySQL 스키마](sql/schema.sql) · [SQL 예제](sql/sample_queries.sql)

## 합성 데이터 추천 예시

위 서울 지도에 사용한 원본 통합표는 공개 저장소에 포함되지 않습니다. 누구나 추천 과정을 실행할 수 있도록 별도의 [합성 데이터](sql/seed_demo.sql)를 제공합니다. 아래는 기본 입력 `Demo Target Area`에 [추천 노트북](notebooks/franchise_recommendation.ipynb)의 계산식을 적용한 예상 결과입니다.

| 단계 | 계산 기준 | 예상 결과 |
| --- | --- | --- |
| 상권 탐색 | 기준 상권을 제외한 7곳의 인구·소득·지출 등으로 코사인 유사도 계산 | B → A → C → D → G |
| 업종 선택 | 상위 5곳의 업종별 매출 합계 비교 | Demo Korean Food · **62억 1천만 원** |
| 브랜드 정렬 | 당기순이익과 신규 개점에 가점, 계약 해지와 초기 비용에 감점 | Demo Food Alpha **149.4점** · Demo Food Beta **115.6점** |

<details>
<summary><b>점수 계산식과 해석의 한계</b></summary>

```text
데모 점수 = 당기순이익 / 1,000,000
          + (신규개점 수 − 계약해지 수) × 10
          − (교육비 + 보증금 + 기타비용 + 단위면적당 인테리어비용) / 1,000,000
```

- **유사도**　결측값은 0으로 채우고 수치 특성을 표준화하지 않아 지출액처럼 단위가 큰 값이 순위에 큰 영향을 줄 수 있습니다. 후보 7곳의 유사도는 소수점 여섯 자리로 반올림하면 모두 `1.000000`입니다. 순위는 반올림 전 값으로 정합니다.
- **추천 점수**　업종 매출은 비교할 업종을 선택할 때 사용합니다. 브랜드의 규칙 기반 점수는 실제 수익률이나 창업 성공 확률을 나타내지 않습니다.

[추천 설계 문서](docs/recommendation-design.md)

</details>

## 문제 해결

### 정제 직후 검증 쿼리가 이전 결과를 읽는 문제

- **현상**　정제 작업이 커밋된 뒤에도 별도 검증 연결에서 최신 결과가 보이지 않을 수 있었습니다.
- **원인**　MySQL의 `REPEATABLE READ`에서 검증 연결이 먼저 연 트랜잭션의 스냅샷을 계속 읽었습니다.
- **조치**　최초 처리와 재실행이 끝날 때마다 검증 연결의 읽기 트랜잭션을 커밋한 뒤 새 트랜잭션에서 결과를 조회했습니다.

[검증 코드](scripts/verify_p0_quality_mysql.py) · [오류 분석과 조치 기록](docs/v2/phase3-4-4-p0-mysql-quality-validation.md#발견한-오류와-조치)

## 데모 실행

Git, Docker Compose, Python이 필요합니다. 기본 설정은 로컬 포트 `3306`을 사용합니다. 아래 절차는 합성 데이터로 추천 과정을 재현합니다. 584,385행을 검증할 때 사용한 원본 파일은 공개 저장소에 포함하지 않았습니다.

**1. 저장소를 내려받고 MySQL을 시작합니다.**

```bash
git clone https://github.com/WJLee0417/seoul-franchise-recommender.git
cd seoul-franchise-recommender
docker compose up -d
docker compose ps
```

처음 생성한 볼륨에 MySQL 8.4가 스키마와 합성 데이터를 순서대로 불러옵니다. 컨테이너가 `healthy` 상태가 되면 다음 단계로 진행합니다.

**2. 가상환경을 만들고 운영체제에 맞는 명령으로 활성화합니다.**

```bash
python -m venv .venv
```

- Windows PowerShell　`.\.venv\Scripts\Activate.ps1`
- macOS / Linux　`source .venv/bin/activate`

**3. 패키지를 설치하고 노트북의 셀을 위에서부터 실행합니다.**

```bash
python -m pip install -r requirements.txt
jupyter notebook notebooks/franchise_recommendation.ipynb
```

유사 상권 5곳과 Folium 지도, 업종별 매출, 브랜드 순위를 차례로 확인할 수 있습니다. 사용 후에는 `docker compose stop`으로 MySQL을 중지합니다.

[실행 환경](docs/demo-environment.md) · [입력 데이터 안내](data/README.md) · [Docker Compose 설정](compose.yaml) · [공개본 보안 검토](docs/security-review.md)
