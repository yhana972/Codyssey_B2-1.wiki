# 저장 구조와 CSV 교환

## 저장 파일

```text
data/
├── transactions/
│   ├── 2025.csv
│   └── 2026.csv
├── categories.csv
└── budgets.csv
```

| 파일 | 내용 | 열 |
|---|---|---|
| `transactions/연도.csv` | 거래 | `id,date,type,amount,category,created_at,memo,tags,recurring_rule_id` |
| `categories.csv` | 카테고리 | `name` |
| `budgets.csv` | 월별 예산 | `month,amount` |

- 파일은 필요할 때 자동으로 만들어진다.
- 거래가 발생한 연도로 파일을 나누고, 월은 날짜 열로 구분한다.
- 인코딩은 UTF-8이고, 엑셀에서 한글이 깨지지 않도록 BOM을 넣는다.
- 거래 파일은 최신순을 유지해야 하므로 직접 고치지 말고 명령어로 변경한다.
- `recurring_rule_id`는 기존 모델과 호환하기 위한 선택 열이다.

## 다른 가계부와 거래 주고받기

교환용 CSV는 저장 파일과 형식이 다르다. 가계부마다 새로 만드는 ID와 등록 시각은 넣지 않는다.

```csv
date,type,category,amount,memo,tags
2026-12-14,expense,식비,8000,"점심, 커피","식사,회사"
2026-12-15,income,급여,100000,,
```

| 열 | 필수 | 형식 |
|---|---|---|
| `date` | O | `YYYY-MM-DD` |
| `type` | O | `income` 또는 `expense` |
| `category` | O | 가져올 가계부에 미리 등록된 카테고리 |
| `amount` | O | 쉼표 없는 양의 정수 |
| `memo` | | 자유롭게 입력 |
| `tags` | | 여러 개는 한 칸 안에서 쉼표로 구분 |

위 예시를 `input.csv`로 저장하면 다음처럼 가져오고 내보낼 수 있다.

```powershell
python -m budget_app import --from input.csv --data-dir practice-data
python -m budget_app export --month 2026-12 --out december.csv --data-dir practice-data
```

### 가져오기

- 인코딩은 UTF-8이며 BOM은 있어도 되고 없어도 된다.
- 거래마다 새 ID를 만들기 때문에 같은 파일을 두 번 가져오면 중복 등록된다.
- 잘못된 행이 나오면 그 자리에서 멈추고 읽은 위치, 원인, 이미 등록한 건수를 알려 준다. 앞에서 등록한 거래는 그대로 남는다.
- 실패한 뒤에는 잘못된 행을 고치고, 이미 등록된 행을 지운 다음 다시 가져온다. 첫 줄의 열 이름은 지우지 않는다.

### 내보내기

- 월 하나 또는 시작일과 종료일 한 쌍을 지정한다.
- 항상 위의 여섯 열을 모두 쓴다. 해당하는 거래가 없으면 헤더만 저장한다.
- 출력할 폴더는 미리 만들어 둔다. 같은 이름의 파일이 있으면 내보내기가 끝난 뒤 새 파일로 바뀐다.
