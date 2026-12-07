# 오현준 (HyunJoon Oh)

**C++ 개발자** — 저장 엔진과 데이터베이스 도구, 크로스플랫폼 네이티브 라이브러리를 만듭니다.

Windows · macOS · Linux 에서 동작하는 라이브러리를 설계하고, 다른 언어에서 가져다 쓸 수 있도록 C ABI 경계를 긋는 일을 주로 합니다.

대표작 세 개를 먼저 두었습니다. 혼자 설계해서 가장 오래 붙들고 있었던 쪽은 저장 엔진 둘(**CanonDB** · **ChronoStore**)이고, 가장 크고 실제 사용처가 많은 쪽은 **DBExplorer**(263,000줄)입니다. 나머지는 아래 [그 외](#그-외) 에 한 줄씩 모았습니다.

| | 저장소 | 한 줄 |
|---:|---|---|
| 1 | [**CanonDB**](#1-canondb--c20-고정-폭-스키마-임베디드-파일-rdbms) | 페이지 · B+Tree · MVCC · ARIES WAL 을 바닥부터 쓴 임베디드 RDBMS |
| 2 | [**ChronoStore**](#2-chronostore--c20-임베디드-시계열로그-스토리지-엔진) | Gorilla 압축과 bit-exact `double` XOR 을 구현한 시계열 엔진 |
| 3 | [**DBExplorer**](#3-dbexplorer--29종-db를-다루는-크로스플랫폼-관리-도구) | 29종 DB 를 런타임 플러그인으로 다루는 Qt 6 관리 도구 |

---

## 1. CanonDB — C++20 고정 폭 스키마 임베디드 파일 RDBMS

[![CanonDB](https://github.com/HyunJoon-1019/CanonDB/actions/workflows/headers.yml/badge.svg)](https://github.com/HyunJoon-1019/CanonDB/actions/workflows/headers.yml) · [저장소](https://github.com/HyunJoon-1019/CanonDB)

관계형 엔진을 바닥부터 만든 것입니다. 8KB 페이지, Clock 버퍼 풀, 고정 키 B+Tree 영속 인덱스, MVCC Snapshot Isolation (First-Committer-Wins), 페이지 델타 기반 ARIES Redo/Undo WAL 을 직접 구현했고, SQL 실행기(`INNER JOIN` · `GROUP BY` · `ORDER BY` · `EXPLAIN`)와 REPL CLI, 순수 C11 ABI, 그리고 그 위에 Python(DB-API 2.0) · Node · JDBC 4.2 · ODBC 3.8 드라이버 네 종을 올렸습니다.

설계의 중심은 **모든 컬럼이 고정 폭**이라는 제약입니다. 그래서 슬롯 디렉터리도 간접 참조도 오버플로 체인도 없고, 슬롯 주소가 산술 한 줄(`page_base + 40 + bitmap + s * row_stride`)로 나옵니다. CLOB · BLOB 을 추가할 때도 이 규칙을 깨지 않았습니다 — 슬롯에는 20바이트 `LobRef` 포인터만 들어가고 실제 바이트는 별도 페이지 체인에 두되, 읽을 때 체인 순환 · 청크 CRC · 길이 · 스트림 CRC 를 각각 확인합니다.

**디스크 포맷은 바이트 오프셋 단위로 공개 명세**([`docs/SPECIFICATION.md`](https://github.com/HyunJoon-1019/CanonDB/blob/main/docs/SPECIFICATION.md))로 적어 두었습니다. 외부 툴이 `.cdb` · `.cdb.wal` 를 직접 파싱할 수 있게 하려는 목적이기도 하지만, 더 큰 이유는 **명세가 틀리면 바로 드러나게** 하려는 것이었습니다. 실제로 명세만 읽고 쓴 독립 리더로 파일 바이트를 해석해 엔진의 SQL 답과 맞춰 봅니다. 이 방식으로 크래시 복구 뒤 `VACUUM` 이 페이지 체인을 끊어 같은 테이블이 순차 스캔 98행 · 인덱스 스캔 117행으로 갈리던 문제와, WAL 중간 프레임의 1비트 손상이 커밋된 트랜잭션을 조용히 버리던 문제를 잡았습니다.

드라이버는 **CanonDB 를 전혀 모르는 외부 도구에 붙여서** 확인했습니다. DBeaver 에 JDBC 드라이버만 Generic 으로 등록하면 테이블 · 컬럼 · 인덱스 메타데이터가 올라오고, DBeaver 가 그 메타데이터만으로 `CREATE TABLE` 을 역조립하고, CLOB · BLOB 셀이 내용 그대로 뜨고, `INNER JOIN` + `GROUP BY` + `ORDER BY` 질의가 돌아갑니다. 엔진 → C11 ABI → JNI → JDBC → 남의 GUI 까지 네 겹의 경계가 한 번에 맞물린다는 확인입니다.

[![DBeaver 에서 CanonDB JDBC 드라이버로 조인·집계 질의](https://raw.githubusercontent.com/HyunJoon-1019/CanonDB/main/docs/images/jdbc-08-join-groupby.png)](https://github.com/HyunJoon-1019/CanonDB#외부-도구에서-실제로-붙여-보기-dbeaver--jdbc-42)

**성능은 SQLite 3.53.0 을 같은 기계 · 같은 워크로드로 함께 돌려 기준선을 뒀습니다.** 자기 숫자만 적어 둔 벤치마크는 빠른지 느린지 알려 주지 않기 때문입니다. 그리고 그 기준선이 바로 문제를 하나 잡아냈습니다 — 21,000행 적재에 **WAL 이 486 MB**, 행당 23 KB 가 쌓이고 있었습니다. 자기 숫자만 봤다면 "적재 16,000 rows/sec" 로 적고 지나갔을 수치입니다.

원인은 B+Tree 로깅이었습니다. 힙 쪽은 바뀐 바이트만 좁게 적는데, B+Tree 쪽은 *처음 달라진 바이트부터 마지막 달라진 바이트까지* 를 한 구간으로 적었습니다. 정렬된 리프 중간에 키를 끼우면 뒤쪽이 통째로 밀리니 그 구간이 페이지 절반쯤 되고, ARIES 를 위해 전·후 이미지를 둘 다 적으니 다시 두 배가 됩니다. 분할·병합이 없는 리프 삽입·삭제를 논리 레코드로 바꿔 **WAL 486 MB → 14 MB(34배), 적재 1,318 ms → 113 ms(11.6배)**, SQLite 대비 적재 격차를 113배에서 10배로 줄였습니다.

설계에서 아낀 지점은 **복구가 페이지 LSN 에 기대지 않는 것**입니다. 보통 논리 redo 는 멱등하지 않아 "이 페이지가 이 레코드를 이미 반영했는가" 를 알 LSN 필드가 필요한데, 리프 엔트리가 `(key, RID)` 전순서 **집합**이라는 점을 쓰면 삽입을 "이미 있으면 넣지 않음", 삭제를 "없으면 지우지 않음" 으로 정의해 연산 자체를 멱등하게 만들 수 있습니다. 8KB 페이지 레이아웃은 그대로입니다. (아낀 것이 바이트는 아닙니다 — `page_lsn` 8바이트는 헤더에 예약되어 있고 쓰이지 않습니다. 아낀 것은 "이미 반영했는가" 를 묻는 단계가 없어진 쪽입니다.) 읽기는 SQLite 와 같은 자리에 있고(PK 포인트 조회 `0.009 ms`), 범위 스캔과 조인은 2~9배, 적재는 아직 5.4배 느립니다 — 불리한 쪽도 원인과 함께 [README](https://github.com/HyunJoon-1019/CanonDB#성능--sqlite-를-기준선으로-두기) 에 그대로 적어 두었습니다.

**남은 10배는 추측으로 메우지 않았습니다.** 적재 경로에서 한 번에 한 가지씩 빼면서(인덱스, 문장당 행 수, 커밋 동기화) 각 조각의 비용을 차이로 뽑는 삭감 벤치마크를 따로 만들고, WAL 은 레코드 종류별 행당 바이트까지 세게 했습니다. 그 표가 가리킨 항목을 차례로 걷어내 **행당 WAL 을 인덱스 없이 428 B → 66 B(85% ↓), 인덱스 둘일 때 698 B → 172 B(75% ↓)**, 적재 시간을 **108.9 ms → 61.7 ms** 로 줄였습니다. 그 뒤 SQLite 비교를 다시 돌려 격차가 **10배에서 5.4배**로 내려온 것을 확인했습니다(적재 WAL 14,186 KB → 3,444 KB).

다시 돌리면서 **비교 자체에 공정하지 않은 데** 를 하나 찾아 고쳤습니다. 준비된 문장 핸들(`Database::Prepare`)을 만든 뒤로도 벤치마크는 CanonDB 쪽만 행마다 SQL 을 다시 파싱하고 있었고, SQLite 쪽은 `sqlite3_prepare_v2` 를 재사용하고 있었습니다. 그 상태의 숫자는 파서 비용을 저장 비용으로 보여 줍니다 — CanonDB 쪽에서 그 몫이 30 ms 였습니다. 이제 양쪽 다 한 번만 준비해 재사용하고, 파싱 몫을 따로 보고 싶을 때를 위해 **양쪽 다** 매번 다시 준비한 값을 한 줄 더 싣습니다. 한쪽만 재면 그 차이가 저장 비용으로 읽히기 때문입니다.

| 걷어낸 것 | 레코드 하나 | |
|---|---:|---:|
| 카탈로그 페이지 (저장마다 8KB) | 16,417 B | 평균 **83 B** |
| 페이지 헤더 (행마다 40 B 전·후) | 113 B | **35 B** |
| 삽입 한 건 (레코드 세 개) | 201 B | **82 B** (레코드 하나) |
| `PageInit` (새 페이지마다 8KB) | 8,192 B | 평균 **143 B** |

앞의 둘은 `PageDelta` 가 전·후 이미지를 둘 다 실으니 바뀐 자리만 적으면 되는데 통째로 적고 있던 것이고, 뒤의 둘은 **전 이미지가 애초에 필요하지 않다**는 것을 알아본 것입니다. 삽입은 빈 슬롯에만 덮어쓰니 점유 비트를 내리면 되돌려지고, 새 페이지는 되돌릴 전 이미지가 아예 없으며 그 8KB 는 대부분 `0x00` 입니다.

네 항목을 다 걷어낸 뒤로는 줄이는 **방향**이 세 번 바뀝니다. 하나는 **레코드를 좁히는 쪽이 아니라 레코드가 생기는 횟수** 입니다. 차례로 올라가는 키에서는 삽입이 늘 맨 오른쪽 리프로 가는데 거기서도 반으로 가르고 있어서, 모든 리프가 절반만 찬 트리가 되어 있었습니다. 맨 오른쪽 리프의 끝에 붙는 삽입이면 왼쪽을 꽉 채우도록 분할 지점을 고르는 한 줄을 바꿨더니, PK 인덱스 리프 채움이 **50.7% → 97.4%**, 노드가 **72개 → 38개**, 노드 분할 델타가 행당 **111 B → 54 B** 가 되었습니다. 흩어진 키 인덱스의 채움률은 56.3% 그대로입니다 — 조건에 "맨 오른쪽" 이 들어가 있어 중간 삽입은 건드리지 않습니다. **노드 최소 채움을 요구하는 불변식이 없다**는 것을 명세와 검증기에서 먼저 확인했기 때문에, 키 하나만 든 노드를 만드는 이 변경이 형식 안에 머물고 명세도 검증기도 손대지 않았습니다.

다른 하나는 **레코드마다 똑같이 붙는 머리말** 입니다. 위 네 항목은 각각 한 가지 레코드를 깎은 것인데, 프레임 머리말 8 B 와 페이로드 메타 25 B 는 종류를 가리지 않고 전부에 붙습니다. `BTreeLeafInsert` 는 실어야 하는 것이 8바이트 키와 6바이트 RID 뿐인데 레코드 하나가 51 B 였습니다 — 데이터보다 머리말이 큽니다. 메타 25 B 중 16 B 가 `lsn` 과 `txn_id` 이고 **둘 다 바로 앞 프레임에서 그대로 따라오는 값**이라, 따라올 수 있으면 싣지 않고 `type` 바이트의 남는 두 비트로 알리게 했습니다(타입 코드가 1..10 이라 하위 6비트로 충분합니다). 적재 한 번에서 프레임 1,823개 중 1,817개가 두 값을 모두 따라올 수 있었고, 레코드 고정 비용이 **33 B → 17 B**, `BTreeLeafInsert` 가 **51 B → 35 B**, 행당 WAL 이 인덱스 둘일 때 **251 B → 203 B** 가 되었습니다.

세 번째는 **같은 바이트를 두 번 싣지 않는 것** 입니다. 남은 가장 큰 한 덩어리가 노드 분할 델타였는데, 버킷을 페이지의 역할로 갈라 보니 프레임이 63개뿐인데 하나가 **16,379 B** — 페이지가 8,192 B 이니 분할 한 번에 노드 하나를 두 번 적고 있었습니다. 분할이 왼쪽(제자리) 노드의 새 이미지를 0 으로 채운 버퍼에서 다시 만들어, 오른쪽으로 옮겨간 절반이 0 으로 덮이면서 구간이 페이지 끝까지 벌어진 것입니다. 처음에는 **그 절반을 아예 지우지 않으려** 했는데(명세는 `key_count` 뒤의 바이트를 정해 두지 않습니다) **크래시 주입 테스트가 이걸 잡았습니다**: 되돌리면 `key_count` 가 다시 늘어나 비워 둔 슬롯이 트리로 되살아나는데, 분할 뒤 그 노드로 들어온 삽입이 `memmove` 로 바로 그 자리를 덮어써 둔 상태라, 롤백한 트리에 **직전 엔트리의 복사본이 끼고 원래 키 하나가 사라집니다** — 개수도 맞고 느슨한 정렬 검사도 통과하는 모양으로. 그래서 그 전 이미지는 로그에 꼭 있어야 하고, 남은 선택은 **한 번만 싣기** 였습니다. 후 이미지가 전부 `0x00` 이라는 것은 레코드 종류가 말해 주면 됩니다 — `PageZeroFill`(타입 11). 리프 분할 한 번이 쌓는 WAL 이 **20,464 B → 10,300 B**, 행당 WAL 이 인덱스 둘일 때 **203 B → 172 B** 가 되었습니다.

여기서 더 줄이는 길(분할 자체를 논리 레코드로)도 재 봤지만 **하지 않기로 하고 왜 아닌지를 적어 두었습니다.** 이 형식에는 의도적으로 페이지 LSN 이 없고, 그래서 논리 레코드의 멱등성은 "다시 적용해도 괜찮다" 가 아니라 "이미 지난 상태에 다시 적용하고 남은 레코드를 전진 재적용하면 결과가 맞는다" 로 성립합니다. 항목 하나를 건드리는 `SlotInsert` · `BTreeLeafInsert` 는 그래서 안전하지만, 분할은 구조 연산이라 다시 적용하면 엉뚱한 엔트리를 형제 노드로 옮겨 뒤 레코드가 만들어 둔 내용을 덮어씁니다. "이미 했는지" 를 가리는 **안정된** 술어가 필요하고, 그걸 주는 것이 바로 페이지 LSN 입니다. 얻는 12 B/행 보다 그 값이 큽니다.

여기서 **접은 설계**도 적어 둡니다. `lsn` 을 프레임 위치에서 계산하는 길(헤더에 첫 `lsn` 만 두기)이 더 단순해 보였지만, 복구 뒤 같은 파일에 이어 붙이면 번호가 한 번 건너뛸 수 있어서 위치 계산이 거기서 **조용히** 어긋납니다. 조용히 어긋나는 규칙보다 한 번 더 적는 규칙을 골랐습니다. WAL 버전은 1 → 2 로 올리면서 **버전 1 도 계속 읽습니다** — 그 파일은 구버전에서 크래시한 뒤 남은 것일 수 있고, 거절하면 복구할 수 있는 데이터를 버리는 것이 됩니다. 그 분기가 동작하는지는 "분기를 뒀다" 로 끝내지 않고, 엔진이 적은 버전 2 WAL 을 **버전 1 배치로 다시 인코딩해서** 복구에 먹이는 테스트로 확인했습니다.

형식이 바뀌는 변경은 **명세를 먼저 고치고, 독립 검증기를 구현이 아니라 명세 글을 보고 다시 쓰고, 그 다음 테스트를 돌리는** 순서로 했고 두 번 다 값을 건졌습니다. 명세를 쓰다 보니 "점유되지 않은 슬롯의 본문은 전부 `0x00`" 이라는 불변식을 글로 적어야 했는데 그게 전 이미지를 생략해도 되는 근거 전부였고, `PageInit` 에서는 "기록하는 쪽은 뒤쪽 `0x00` 을 최대한 잘라야 한다" 를 **요구로** 적어 두니 자르기를 빼먹은 기록이 형식 위반이 되어 검증기가 잡아냅니다. 성능 최적화가 형식 불변식이 되면 되돌아가는 것을 검증기가 막습니다.

**측정에서 배운 것 둘.** 하나는 **WAL 바이트 수는 실행마다 한 바이트까지 같은데 시간은 10% 안에서 흔들리고, 그 폭이 조각 하나의 크기만 할 때도 있다**는 것입니다. 그래서 어디를 고칠지는 흔들리지 않는 숫자로 정했습니다 — 바이트 수, 레코드 건수, 버퍼 고정 횟수, 트리 기하. 인덱스 유지 비용도 시간으로 더 쪼개지 않고 이렇게 셌더니, 키 비교는 행당 38회로 비용이 아니고 대신 **PK 인덱스의 리프 채움률이 50.7%** 라는 것이 나왔습니다 — 차례로 올라가는 키인데 끝에서조차 반으로 갈라고 있다는 뜻입니다. 위의 끝 분할 한 줄이 여기서 나왔습니다. 시간으로는 "인덱스가 비싸다" 까지만 보이던 것이 기하를 읽자 **왜** 비싼지로 바뀌었고, 그게 바로 고칠 수 있는 항목이 됐습니다.

다른 하나는 **테스트가 노린 자리를 정말 때리는지 확인해야 한다**는 것입니다. `PageInit` 자르기에서 제일 위험한 곳은 재사용된 페이지에 redo 할 때 뒤쪽을 `0x00` 으로 채우는지인데, `DROP TABLE` + 재사용으로 그 상황을 만들려 했더니 **적용기를 일부러 깨 놓아도 테스트가 통과했습니다**. 프리 경로가 비운 페이지를 미리 밀어 주기 때문이었습니다. 그래서 복구 전 이미지에 직접 쓰레기를 채워 넣습니다. 깨 보지 않았으면 검사하고 있다고 착각한 채 넘어갈 자리였고, 그 뒤로 새 회귀 테스트는 고치기 전 코드로 돌려 실패하는 것을 먼저 보고 남깁니다. 끝 분할에서는 한 걸음 더 갔습니다 — 흩어진 키의 채움률 하한은 "고치기 전" 이 없는 반대 방향 보험이라 그냥 두면 통과만 하는 줄일 수 있었으므로, 조건을 일부러 넓혀 그 줄이 리프 2,091개 · 채움 1.7% 로 무너지는 것을 보고 남겼습니다. 하한은 걸어 두기만 하면 장식입니다.

**속도만 여덟 번 줄이고 나서, 한 번도 재지 않은 축을 찾았습니다** — 데이터 파일 자체가 깨졌을 때 어떻게 되는가. 디스크는 512B · 4KB 섹터 단위로만 원자적으로 쓰는데 페이지는 8KB 이니, 내려쓰는 중에 전원이 나가면 앞뒤가 다른 세대인 페이지가 남습니다. 재 보니 가장 나쁜 쪽이었습니다 — 300행 중 뒤 4KB 만 옛 이미지로 되돌렸더니 **파일이 열리고, `COUNT(*)` 도 300 으로 맞고, 41행이 커밋 전 값으로 되살아났습니다.** 조용한 데이터 손상이고 개수 검사로는 절대 안 잡힙니다. 왜 여태 안 보였는지도 확인했습니다 — 크래시 주입 하네스가 WAL 을 먼저 플러시하고 죽으므로 데이터 페이지는 늘 멀쩡하고, 시나리오 5개 × 지점 15개가 전부 "얌전하게 죽은 경우" 한 가지를 돌고 있었습니다. 그래서 `TupleData` · `BTree*` 페이지에 **자기 CRC-32** 를 넣었습니다(포맷 버전 3). WAL 프레임 CRC 는 "적어 둔 기록이 온전한가" 를 보증하지 "그 기록을 적용받는 페이지가 온전한가" 는 말해 주지 않습니다. 자리는 전에 `0` 으로만 남아 있던 예약 4바이트라 **페이지 배치가 버전 2 와 똑같고**, 체크섬을 디스크에서만 들고 있게 해서(내려쓸 때 찍고, 읽고 검사한 뒤 그 자리를 `0` 으로 되돌림) **WAL 레코드 11가지와 복구 3단계를 하나도 건드리지 않았습니다.** 값도 공짜에 가깝습니다 — 적재 61.4 → 61.2 ms, 포인트 조회 p50 과 WAL 바이트는 그대로. 버퍼 풀에서 맞은 페이지는 안 건드리기 때문입니다. **그리고 여기서 멈춘 것도 적어 둡니다**: 체크섬은 알려 줄 뿐 고쳐 주지 않습니다. 살아남으려면 그 페이지의 온전한 이미지가 로그에 있어야 하는데 지금은 좁은 델타뿐이라, 얻은 것은 "조용한 오답" 이 "분명한 실패" 가 된 것이고 그게 전부입니다. 반쯤 한 일을 다 한 것처럼 적지 않는 것이 여기서 정한 방식이라 그 자리에서 한 번 끊어 적었고, 다음 단계가 그걸 고쳤습니다.

**다음 한 걸음은 체크섬이 하지 않는 일이었습니다** — 알려 줄 뿐 고쳐 주지 않습니다. 살아남으려면 그 페이지의 온전한 이미지가 로그에 있어야 하므로, **체크포인트 구간 안에서 그 페이지를 처음 수정하기 직전에 8KB 전체 이미지를 한 장 싣게** 했습니다(PostgreSQL 의 `full_page_writes`). Redo 가 **디스크를 읽지 않고** 그 이미지를 통째로 쓴 뒤 뒤따르는 좁은 레코드들이 그 위에 LSN 순서로 올라갑니다. 이 모양을 고른 이유는 **이미 세워 둔 멱등성 논증이 그대로 서기** 때문입니다 — 이미지 하나만 싣고, 구간 전체를 통째로 덮어쓰고, 다시 돌려도 결과가 같고, 형제 페이지를 읽지 않습니다. `PageZeroFill` 과 같은 모양이라 **페이지 LSN 이 여전히 필요 없습니다.** Undo 는 아무것도 하지 않습니다 — 이 이미지는 "구간이 시작될 때의 모습" 이지 "이 트랜잭션이 시작될 때의 모습" 이 아닙니다. 테스트는 그 크래시의 디스크 모습을 바이트로 짭니다(체크포인트가 거의 다 내려쓴 데이터 파일 + 한 페이지만 반쯤 쓰임 + 아직 잘리지 않은 WAL). 열면 300행이 전부 커밋 후 값으로 돌아옵니다. **깨뜨려 보고 남겼습니다**: 이미지 로깅을 끄면 "이미지가 없다" 에서 실패하고, redo 를 "읽어서 덧칠" 로 바꾸면 체크섬 불일치로 아예 열리지 않습니다.

**값에서 두 번 배웠습니다.** 하나는 **적재가 공짜라는 것** 입니다 — 적재가 만드는 페이지는 전부 새 페이지이고 `PageInit` 이 이미 통째 이미지이므로, 21,000행 적재에서 이미지 레코드가 **하나도 안 나옵니다**(행당 WAL 172 B 그대로). 값이 드러나는 자리는 이미 있는 페이지를 다시 더럽히는 쪽이고, 체크포인트 직후의 전체 `UPDATE` 한 번이 최악입니다 — 2,000행에서 `549 → 821 KB`(**+49.5%**, 이미지 38장). 같은 `UPDATE` 를 20회 돌리면 자동 체크포인트와 재수정이 값을 나눠 받아 **+5.2%** 로 떨어집니다. 체크섬 단계에서 이 자리에 "+53%, 행당 259 B" 라고 적어 뒀던 것은 **틀렸고** 그렇게 적어 뒀습니다 — 파일 크기를 페이지 수로 나눠 "모든 페이지가 이미지 한 장씩" 으로 셌는데, 재지 않고 계산한 값이었습니다. 다른 하나는 **바이트가 안 늘어도 느려질 수 있다**는 것입니다: 처음 쓴 코드는 구간 검사보다 "뒤쪽 0x00 자르기" 를 앞에 둬서 이미 이미지를 실은 페이지에도 8KB 를 매번 훑었고, 적재가 **61 → 124 ms 로 두 배** 가 됐습니다. 로그 바이트는 한 바이트도 늘지 않아 바이트 수만 보면 공짜로 보이는 자리였습니다 — 흔들리지 않는 숫자로 자리를 고른다는 규칙에도 사각이 있다는 뜻입니다.

ctest 45 케이스가 Windows · Linux · macOS Debug · Release 에서 통과하고, 다중 스레드 트랜잭션 스트레스 테스트를 Clang ThreadSanitizer 빌드로 함께 돌립니다. 엔진이 디스크에 무엇을 썼는지 보는 전용 도구도 따로 만들었습니다 → [**Canon Studio**](https://github.com/HyunJoon-1019/CanonStudio).

---

## 2. ChronoStore — C++20 임베디드 시계열·로그 스토리지 엔진

[![ChronoStore](https://github.com/HyunJoon-1019/ChronoStore/actions/workflows/ci.yml/badge.svg)](https://github.com/HyunJoon-1019/ChronoStore/actions/workflows/ci.yml) · [저장소](https://github.com/HyunJoon-1019/ChronoStore) *(100% 오픈소스)*

CanonDB 보다 먼저 만든 시계열 저장 엔진입니다. 디스크 포맷(`.tsseg`) · WAL · 인덱스 · 압축을 직접 설계했고, Gorilla Delta-of-Delta 타임스탬프와 **bit-exact `double` XOR 압축**을 구현했습니다.

압축은 "거의 맞음" 이 통하지 않는 영역입니다. 복원된 `double` 이 원본과 1비트라도 다르면 틀린 것이라서, 가장 깐깐하게 테스트한 부분입니다. CRC-32 기반 WAL 크래시 테일 복구와 `mmap` 기반 Zero-Copy 범위 조회, 순수 C11 ABI 를 함께 제공합니다.

배치 적재 100만 포인트(100 시리즈) **3,563,130 points/sec**(0.281 s, 압축률 2.43x), 단일 시리즈 3.6k 포인트 범위 조회 `p50=0.190 ms`. GoogleTest 29건 + C11 ABI 테스트 1건이 Debug · Release 에서 통과합니다.

---

## 3. DBExplorer — 29종 DB를 다루는 크로스플랫폼 관리 도구

[![DBExplorer](https://raw.githubusercontent.com/HyunJoon-1019/DBExplorer/main/docs/images/01-main-ui.png)](https://github.com/HyunJoon-1019/DBExplorer)

Qt 6 기반 멀티 DBMS 도구입니다. 데이터베이스별 기능을 **런타임 로드 플러그인**으로 분리해, 신규 DB 추가가 코어 수정 없이 끝나도록 설계했습니다. 플러그인이 구현할 계약은 팩토리 메서드 17개짜리 인터페이스 하나인데 **필수는 4개뿐이고 나머지는 `nullptr` 기본 구현**이어서, ASH 모니터처럼 Oracle 계열에만 있는 기능은 해당 플러그인만 구현하고 코어는 반환값으로 메뉴 노출을 결정합니다. Altibase · Tibero · CUBRID · Goldilocks · SunDB · MachBase 같은 국산 DBMS 도 Oracle · SAP HANA · Snowflake · BigQuery 와 같은 인터페이스로 붙습니다.

필요한 기반 라이브러리는 직접 만들었습니다.

| 구성 | 역할 | 규모 |
|---|---|---:|
| [**DBExplorer**](https://github.com/HyunJoon-1019/DBExplorer) [![](https://github.com/HyunJoon-1019/DBExplorer/actions/workflows/interfaces.yml/badge.svg)](https://github.com/HyunJoon-1019/DBExplorer/actions/workflows/interfaces.yml) | 본체 · 코어 · DB 플러그인 29종 | 126,299줄 |
| └ DBExplorer-Probe | 27종 DB 3계층 자동 검증 스위트 | 29,364줄 |
| [**JDBCHelper**](https://github.com/HyunJoon-1019/JDBCHelper) [![](https://github.com/HyunJoon-1019/JDBCHelper/actions/workflows/headers.yml/badge.svg)](https://github.com/HyunJoon-1019/JDBCHelper/actions/workflows/headers.yml) | JNI 브리지 + 내장 JVM + SSH 터널링 | 78,732줄 |
| [**DBExplorerUI**](https://github.com/HyunJoon-1019/DBExplorerUI) [![](https://github.com/HyunJoon-1019/DBExplorerUI/actions/workflows/headers.yml/badge.svg)](https://github.com/HyunJoon-1019/DBExplorerUI/actions/workflows/headers.yml) | Qt 컴포넌트 라이브러리 42종 | 23,289줄 |
| [**FileDBHelper**](https://github.com/HyunJoon-1019/FileDBHelper) [![](https://github.com/HyunJoon-1019/FileDBHelper/actions/workflows/headers.yml/badge.svg)](https://github.com/HyunJoon-1019/FileDBHelper/actions/workflows/headers.yml) | DuckDB 기반 Parquet 입출력 | 5,312줄 |
| | | **263,000줄** |

27종 DB 를 Unit / Smoke / GUI 3계층으로 검증하는 전용 하네스를 따로 만들었습니다. GUI 계층은 플러그인을 실제로 로드해 offscreen 위젯을 띄우고 셀 텍스트까지 확인하며, 헤드리스 CLI 와 Markdown 리포트를 지원해 CI 에 그대로 물릴 수 있습니다. 공개 저장소에는 **실행 화면 · 아키텍처 인터페이스 · API 헤더 · 문서 · 테스트**를 올려두었고 구현부는 비공개입니다.

---

## 그 외

| 저장소 | 한 줄 |
|---|---|
| [**Canon Studio**](https://github.com/HyunJoon-1019/CanonStudio) [![](https://github.com/HyunJoon-1019/CanonStudio/actions/workflows/protocol.yml/badge.svg)](https://github.com/HyunJoon-1019/CanonStudio/actions/workflows/protocol.yml) | CanonDB 가 디스크에 무엇을 썼는지 보는 Electron · React 도구. 8KB 페이지를 바이트 단위로 펼치고 **베이스라인 대비 바이너리 diff** 로 바뀐 바이트만 짚어줍니다. 엔진은 별도 프로세스로 띄워 줄 단위 JSON 으로 통신합니다 |
| [**Sentinel**](https://github.com/HyunJoon-1019/Sentinel) [![](https://github.com/HyunJoon-1019/Sentinel/actions/workflows/integrity.yml/badge.svg)](https://github.com/HyunJoon-1019/Sentinel/actions/workflows/integrity.yml) | Header-only 크래시 포렌식. **할당 → 해제 → 크래시** 생명주기를 스택 트레이스와 함께 남깁니다. 핸들러 안에서는 `malloc` 도 쓸 수 없어 async-signal-safe 라이터를, 할당 테이블은 lock-free 로 직접 구현했습니다 |
| [**SecurityKit**](https://github.com/HyunJoon-1019/SecurityKit) [![](https://github.com/HyunJoon-1019/SecurityKit/actions/workflows/headers.yml/badge.svg)](https://github.com/HyunJoon-1019/SecurityKit/actions/workflows/headers.yml) | C++17 보안 유틸리티 20개 모듈. primitive 는 Mbed TLS 4.1.0 PSA Crypto 에 맡기고 Argon2id · bcrypt 는 RFC 9106 과 OpenBSD 구현을 보고 직접 작성했습니다. 판정은 **외부 공표 벡터로만** 하고, 기대값 자체도 CI 가 파이썬으로 다시 계산해 대조합니다 |
| [**PulseGrid**](https://github.com/HyunJoon-1019/PulseGrid) [![](https://github.com/HyunJoon-1019/PulseGrid/actions/workflows/ci.yml/badge.svg)](https://github.com/HyunJoon-1019/PulseGrid/actions/workflows/ci.yml) · **[라이브 데모](https://hyunjoon-1019.github.io/PulseGrid/)** | C++20 → WebAssembly 브라우저 로그 분석기. 124 KB `.wasm` 코어가 25만 행(33.41 MB) JSONL 을 **166.6 ms(200.6 MB/s)** 로 컬럼화하고, 전체 텍스트 스캔은 순수 JS 대비 4.15배 빠릅니다. 서버 업로드 없이 브라우저에서 바로 눌러 보실 수 있습니다 |
| [**CoreKit**](https://github.com/HyunJoon-1019/CoreKit) [![](https://github.com/HyunJoon-1019/CoreKit/actions/workflows/headers.yml/badge.svg)](https://github.com/HyunJoon-1019/CoreKit/actions/workflows/headers.yml) | C++17 산업용 유틸리티 12개 모듈. 네트워크 모듈(13,286줄)에 ACME 인증서 자동 발급 · mDNS 탐색 · NAT 포트 매핑 · HTTP/WebSocket · SMTP 가 들어 있습니다. 오류는 예외 대신 `Result<T>` 로 돌려 C ABI 경계를 넘깁니다. 174개 케이스가 AddressSanitizer Debug 에서도 통과합니다 |

---

## 작업의 성격

**"테스트가 통과한다" 를 믿지 않기** — 같은 실수를 두 프로젝트에서 서로 다른 모습으로 만났습니다. SecurityKit 에서는 직접 쓴 Argon2id 가 왕복 테스트를 전부 통과하면서 표준과 다른 값을 내고 있었고, CanonDB 에서는 `FROM a LEFT JOIN b` 의 `LEFT` 가 테이블 별칭으로 삼켜져 조용히 `INNER JOIN` 으로 처리되고 있었습니다. 둘 다 문법 오류도 없고 결과도 그럴듯해서 호출부는 알 수 없습니다. 그래서 지금은 **판정 기준을 구현 밖에 두는 쪽**으로 작업합니다 — 외부 공표 벡터, 바이트 단위 공개 명세, 그 명세만 읽고 쓴 독립 파서, 남의 도구에 실제로 붙여 보기, 그리고 비교할 기준선 두기.

**비교할 기준선을 두기** — 벤치마크에 자기 숫자만 적으면 읽는 쪽은 그게 빠른지 느린지 알 수 없고, **쓰는 쪽도 모릅니다.** CanonDB 에 SQLite 기준선을 두고 나서야 B+Tree 리프 삽입이 행당 23 KB 의 WAL 을 쌓고 있다는 게 보였습니다. 자기 숫자만 봤다면 그냥 "16,000 rows/sec" 로 적고 지나갔을 수치입니다. 고친 뒤에도 아직 5.4배 느린 쪽은 원인과 함께 그대로 적어 두었고, 공정하게 맞춘 조건과 **맞출 수 없는 조건**도 벤치마크 소스 머리에 함께 적었습니다. 그 "맞출 수 없는 조건" 하나가 나중에 맞출 수 있게 되었는데도 벤치마크가 옛 모양으로 남아 있었던 것 — CanonDB 쪽만 SQL 을 매번 다시 파싱하던 것 — 도 다시 재면서 찾아 고쳤습니다. **기준선은 한 번 두고 끝나는 게 아니라, 고친 것에 맞춰 같이 손봐야 공정한 채로 남습니다.**

**C ABI 설계** — 공개 함수 전부 `noexcept`, 객체 포인터 대신 64비트 핸들을 반환합니다. C++ 예외가 모듈 경계를 넘지 않으므로 C#(P/Invoke) · Python(ctypes) 바인딩이 추가 래퍼 없이 붙습니다. CI 가 매 푸시마다 공개 헤더를 **순수 C11 로 컴파일해** 이 계약이 깨지지 않았는지 검증합니다.

**MFC → Qt 마이그레이션** — DBExplorerUI 의 모든 컴포넌트에 대응하는 MFC 클래스를 문서에 매핑해 두었습니다. 레거시 Windows 데스크톱 코드를 크로스플랫폼으로 옮기는 경로를 설계한 결과물입니다.

---

## 기술 스택

```
언어      C++17/20 · C · Java · Python · TypeScript
UI        Qt 6 · MFC · Scintilla · React · Electron · Monaco · HTML5 Canvas
데이터    JDBC · ODBC · DuckDB · Parquet · Apache Arrow · Gorilla TSDB
스토리지  8KB 페이지 · B+Tree · MVCC Snapshot Isolation · ARIES WAL · CRC-32
암호      Mbed TLS 4.x (PSA Crypto) · Argon2 · bcrypt · JWT · ACME
빌드      CMake · Emscripten (WASM) · MSVC · Clang · GCC · GitHub Actions
검증      GoogleTest · vitest · AddressSanitizer · ThreadSanitizer
플랫폼    Windows · macOS (Intel/Apple Silicon) · Linux · WebAssembly
```

---

<sub>공개 저장소의 코드는 열람과 기술 검토 목적으로 제공됩니다. 구현부 열람이나 상세한 내용이 필요하시면 이슈로 남겨주세요.</sub>
