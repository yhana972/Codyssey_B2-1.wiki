# 저장 구조와 CSV 교환

파일은 필요할 때 생성한다. 텍스트 인코딩은 UTF-8이며 프로그램이 작성하는 CSV에는 BOM과 헤더가 있다.

```text
data/
├── transactions/
│   ├── 2025.csv
│   └── 2026.csv
├── categories.csv
└── budgets.csv
```

거래 발생 연도로 파일을 나누고 날짜 열로 월을 구분한다. 거래 파일에는 `id,date,type,amount,category,created_at,memo,tags,recurring_rule_id`를 저장한다. 마지막 열은 기존 모델과 호환되는 선택 필드다. 카테고리 파일은 `name`, 예산 파일은 `month,amount`를 사용한다. 연도 파일은 프로그램이 최신순으로 유지하므로 변경할 때는 CLI를 사용한다.

## 다른 가계부와 거래 주고받기

교환 파일은 UTF-8(입력 BOM 선택)과 헤더를 사용한다. 필수 열은 `date,type,category,amount`이고 선택 열은 `memo,tags`다. 내보내기는 항상 여섯 열을 쓴다.

```csv
date,type,category,amount,memo,tags
2026-12-14,expense,식비,8000,"점심, 커피","식사,회사"
2026-12-15,income,급여,100000,,
```

카테고리는 대상 가계부에 미리 등록한다. 날짜는 YYYY-MM-DD, 금액은 천 단위 구분 기호 없는 양의 정수다. 여러 태그는 한 셀 안에서 쉼표로 구분한다. 거래마다 새 ID와 등록 시각을 발급하므로 같은 파일을 두 번 가져오면 거래도 두 번 등록된다. 중간에 잘못된 행이 나오면 멈추고 이미 등록한 건수를 알려 준다. 수정 후 실패한 행부터 다시 가져온다.

내보내기는 월 하나 또는 시작·종료일 한 쌍을 지정한다. 결과가 없으면 헤더만 저장한다. 출력 경로의 부모 폴더는 미리 만들어 둔다. 기존 출력 파일은 내보내기가 끝나면 교체된다.

위 예시를 input.csv로 저장했다면 다음처럼 가져와 기간을 지정해 내보낼 수 있다.

```powershell
python -m budget_app import --from input.csv --data-dir practice-data
python -m budget_app export --month 2026-12 --out december.csv --data-dir practice-data
```
