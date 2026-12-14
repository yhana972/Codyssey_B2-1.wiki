# 시작하기와 명령어

Python 3.10 이상에서 표준 라이브러리만 사용한다.

`budget_app` 폴더가 있는 프로젝트 루트에서 실행한다. 예시는 PowerShell 기준이다.

```powershell
python -m budget_app --help
python -m budget_app add --data-dir practice-data
python -m budget_app list --limit 3 --data-dir practice-data
```

`add`는 거래 날짜(YYYY-MM-DD), 유형(income 또는 expense), 카테고리, 금액, 메모, 태그를 차례로 묻는다. 금액은 수입·지출 모두 양의 정수(원)다. 메모와 태그는 엔터로 생략할 수 있다. 태그는 쉼표로 나누며 앞뒤 공백과 중복을 정리한다. 저장이 끝나면 수정·삭제에 사용할 고유 ID가 출력된다.

처음 카테고리가 필요해지면 식비·교통·주거·급여·기타를 생성한다. 거래 입력 중 모르는 카테고리를 입력하면 등록, 수정, 취소를 선택할 수 있다.

## 명령별 사용법

아래 예시는 기본 저장 폴더인 `./data`를 사용한다. 위에서 입력한 연습 거래를 다루려면 각 명령 **끝에** `--data-dir practice-data`를 붙인다. 각 명령과 하위 명령은 `--help`를 지원한다.

| 작업 | 명령 |
|---|---|
| 거래 입력 | `python -m budget_app add` |
| 최신 거래 조회 (기본 10건) | `python -m budget_app list --limit 3` |
| 여러 조건으로 검색 | `python -m budget_app search --from 2026-12-01 --to 2026-12-31 --category 식비 --type expense --q 점심 --tag 회사` |
| 거래 수정 (옵션 방식) | `python -m budget_app update --id 거래ID --amount 8500 --memo "팀 점심"` |
| 거래 삭제 | `python -m budget_app delete --id 거래ID` |
| 월 예산 설정 또는 변경 | `python -m budget_app budget set --month 2026-12 --amount 300000` |
| 월별 정산과 예산 확인 | `python -m budget_app summary --month 2026-12 --top 3` |
| 카테고리 등록·조회·삭제 | `python -m budget_app category add --name 도서`, `python -m budget_app category list`, `python -m budget_app category remove --name 도서` |
| CSV 가져오기 | `python -m budget_app import --from input.csv` |
| 한 달 내보내기 | `python -m budget_app export --month 2026-12 --out december.csv` |
| 기간 내보내기 | `python -m budget_app export --from 2026-11-15 --to 2026-12-15 --out period.csv` |

- 목록·검색 결과는 거래일 내림차순이며 같은 날은 등록 시각이 늦은 거래부터 표시한다. 검색은 입력한 조건을 모두 적용한다. 날짜 양 끝은 포함하며 메모는 부분 일치, 태그는 전체 일치로 비교한다.
- 수정·삭제에는 목록에서 복사한 전체 ID가 필요하다. 수정할 필드는 `--date`, `--type`, `--category`, `--amount`, `--memo`, `--tags` 중 하나 이상 지정한다. ID와 등록 시각은 유지된다. 어느 연도에서든 사용 중인 카테고리는 삭제할 수 없다.
- 요약에는 총수입·총지출·잔액(수입−지출)과 카테고리별 지출 합계 상위 N개(기본 3)가 나온다. 예산이 있으면 월 전체 지출의 사용률을 표시하고, 지출이 예산보다 크면 초과 금액을 알려 준다.
