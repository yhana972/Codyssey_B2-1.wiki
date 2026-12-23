# 시작하기와 명령어

Python 3.10 이상에서 표준 라이브러리만 사용한다. `budget_app` 폴더가 있는 프로젝트 루트에서 실행하며, 예시는 PowerShell 기준이다.

## 첫 거래 등록하기

```powershell
python -m budget_app add --data-dir practice-data
python -m budget_app list --data-dir practice-data
```

`--data-dir practice-data`는 연습용 폴더에 저장하라는 뜻이다. 생략하면 `data` 폴더를 사용한다.

`add`는 아래 값을 차례로 묻고, 저장이 끝나면 거래 ID를 출력한다.

| 항목 | 입력 형식 |
|---|---|
| 거래 날짜 | `2026-12-01` |
| 거래 유형 | `income`(수입) 또는 `expense`(지출) |
| 카테고리 | 등록된 이름. 없는 이름이면 등록, 수정, 취소 중에서 고른다 |
| 금액 | 원 단위 양의 정수. 쉼표 없이 `8000` |
| 메모 | 생략 가능 |
| 태그 | 쉼표로 구분. 생략 가능. 앞뒤 공백과 중복은 자동으로 정리한다 |

기본 카테고리는 식비, 교통, 주거, 급여, 기타다.

## 명령별 사용법

표에서는 앞의 `python -m budget_app`을 생략했다. 연습 데이터를 다루려면 명령 끝에 `--data-dir practice-data`를 붙인다.

### 거래

| 작업 | 명령 |
|---|---|
| 추가 | `add` |
| 최신순 조회 (기본 10건) | `list --limit 3` |
| 수정 | `update --id 거래ID --amount 8500 --memo "팀 점심"` |
| 삭제 | `delete --id 거래ID` |

- 거래 ID는 `list`와 `search` 결과의 맨 앞에 나오며, 전체를 복사해서 쓴다.
- 같은 날짜의 거래는 나중에 등록한 것부터 나온다.
- 수정은 `--date`, `--type`, `--category`, `--amount`, `--memo`, `--tags` 중 바꿀 것만 지정한다. ID와 등록 시각은 유지된다.
- `--tags`는 기존 태그에 더하지 않고 전체를 바꾼다.

### 검색

| 조건 | 명령 |
|---|---|
| 기간 (양 끝 포함) | `search --from 2026-12-01 --to 2026-12-31` |
| 카테고리 | `search --category 식비` |
| 수입 또는 지출 | `search --type expense` |
| 메모 (일부 일치) | `search --q 점심` |
| 태그 (전체 일치) | `search --tag 회사` |

조건을 여러 개 지정하면 모두 만족하는 거래만 나온다.

### 카테고리

| 작업 | 명령 |
|---|---|
| 조회 | `category list` |
| 등록 | `category add --name 도서` |
| 삭제 | `category remove --name 도서` |

어느 연도에서든 거래가 사용 중인 카테고리는 삭제할 수 없다.

### 예산과 월 정산

| 작업 | 명령 |
|---|---|
| 월 예산 설정, 변경 | `budget set --month 2026-12 --amount 300000` |
| 월 정산 | `summary --month 2026-12 --top 3` |

월 정산은 총수입, 총지출, 잔액(수입 - 지출), 지출이 큰 카테고리 순위(기본 3개)를 보여 준다. 예산이 있으면 사용률을 함께 표시하고, 초과하면 경고한다.

### CSV 가져오기와 내보내기

| 작업 | 명령 |
|---|---|
| 가져오기 | `import --from input.csv` |
| 한 달 내보내기 | `export --month 2026-12 --out december.csv` |
| 기간 내보내기 | `export --from 2026-11-15 --to 2026-12-15 --out period.csv` |

파일 형식은 [[저장 구조와 CSV 교환|CSV]]에서 설명한다.

## 오류가 났을 때

오류가 나면 원인과 해결 힌트를 보여 준다.

```text
[오류] 없는 거래 ID입니다: nope
[힌트] list 또는 search로 거래 ID를 확인한 뒤 전체를 복사해 입력하세요.
```

| 종료 코드 | 뜻 |
|---|---|
| `0` | 성공 |
| `1` | 실행 중 오류. 잘못된 값, 파일 오류, 입력 중단 등 |
| `2` | 명령이나 옵션을 잘못 입력함 |

PowerShell에서는 명령을 실행한 직후 `$LASTEXITCODE`로 확인한다. 명령이 생각나지 않으면 `python -m budget_app --help`를, 옵션이 궁금하면 `python -m budget_app search --help`처럼 실행한다.
