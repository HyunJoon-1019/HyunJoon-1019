# 오현준 (HyunJoon Oh)

**C++ 개발자** — 저장 엔진과 데이터베이스 도구, 크로스플랫폼 네이티브 라이브러리를 만듭니다.

Windows · macOS · Linux 에서 동작하는 라이브러리를 설계하고, 다른 언어에서 가져다 쓸 수 있도록 C ABI 경계를 긋는 일을 주로 합니다.

아래는 **기술적으로 어려웠던 순서**로 정리했습니다. 규모가 가장 큰 것은 세 번째 묶음의 DBExplorer(263,000줄)이지만, 혼자 설계해서 가장 오래 붙들고 있었던 쪽은 첫 번째 묶음의 저장 엔진들입니다.

| | 묶음 | 저장소 |
|---:|---|---|
| 1 | 바닥부터 만든 저장 엔진 | [CanonDB](#canondb--c20-고정-폭-스키마-임베디드-파일-rdbms) · [Canon Studio](#canon-studio--엔진이-디스크에-무엇을-썼는지-보는-도구) · [ChronoStore](#chronostore--c20-임베디드-시계열로그-스토리지-엔진) |
| 2 | 제약 안에서의 시스템 프로그래밍 | [Sentinel](#sentinel--header-only-c-크래시-포렌식) · [SecurityKit](#securitykit--c17-크로스플랫폼-보안-유틸리티) · [PulseGrid](#pulsegrid--c20-webassembly-브라우저-로그-분석기) |
| 3 | 규모와 아키텍처 | [DBExplorer 가족](#dbexplorer--29종-db를-다루는-크로스플랫폼-관리-도구) · [CoreKit](#corekit--c17-크로스플랫폼-산업용-유틸리티-프레임워크) |

---

# 1. 바닥부터 만든 저장 엔진

디스크 포맷 · WAL · 인덱스 · 동시성 제어를 직접 설계한 것들입니다. 이쪽 일이 어려운 이유는 기능이 많아서가 아니라, **"거의 맞는 상태" 와 "깨진 상태" 가 크래시가 날 때까지 구분되지 않는다**는 점에 있습니다. 그래서 둘 다 바이트 단위 명세를 먼저 쓰고, 그 명세를 기준으로 검증하는 쪽으로 작업했습니다.

## CanonDB — C++20 고정 폭 스키마 임베디드 파일 RDBMS

[![CanonDB](https://github.com/HyunJoon-1019/CanonDB/actions/workflows/headers.yml/badge.svg)](https://github.com/HyunJoon-1019/CanonDB/actions/workflows/headers.yml) · [저장소](https://github.com/HyunJoon-1019/CanonDB)

관계형 엔진을 바닥부터 만든 것입니다. 8KB 페이지, Clock 버퍼 풀, 고정 키 B+Tree 영속 인덱스, MVCC Snapshot Isolation (First-Committer-Wins), 페이지 델타 기반 ARIES Redo/Undo WAL 을 직접 구현했고, SQL 실행기(`INNER JOIN` · `GROUP BY` · `ORDER BY` · `EXPLAIN`)와 REPL CLI, 순수 C11 ABI, 그리고 그 위에 Python(DB-API 2.0) · Node · JDBC 4.2 · ODBC 3.8 드라이버 네 종을 올렸습니다.

설계의 중심은 **모든 컬럼이 고정 폭**이라는 제약입니다. 그래서 슬롯 디렉터리도 간접 참조도 오버플로 체인도 없고, 슬롯 주소가 산술 한 줄(`page_base + 40 + bitmap + s * row_stride`)로 나옵니다. CLOB · BLOB 을 추가할 때도 이 규칙을 깨지 않았습니다 — 슬롯에는 20바이트 `LobRef` 포인터만 들어가고 실제 바이트는 별도 페이지 체인에 두되, 읽을 때 체인 순환 · 청크 CRC · 길이 · 스트림 CRC 를 각각 확인합니다.

가장 공들인 쪽은 **공간 회수**입니다. MVCC 는 `UPDATE` 마다 구 버전을 남기는데, 그걸 회수하지 않으면 파일이 무한히 커집니다. 200행 테이블에 전체 `UPDATE` 를 20회 돌리면 56 KB → 632 KB 가 되는데, `VACUUM` 이 죽은 슬롯 4,000개와 빈 페이지 76개를 걷어내고 파일 말미를 물리 절단해 **56 KB 로 되돌립니다.** 인덱스 엔트리를 먼저 지운 뒤 슬롯을 비워 dangling RID 를 남기지 않습니다.

**디스크 포맷은 바이트 오프셋 단위로 공개 명세**([`docs/SPECIFICATION.md`](https://github.com/HyunJoon-1019/CanonDB/blob/main/docs/SPECIFICATION.md))로 적어 두었습니다. 외부 툴이 `.cdb` · `.cdb.wal` 를 직접 파싱할 수 있게 하려는 목적이기도 하지만, 더 큰 이유는 **명세가 틀리면 바로 드러나게** 하려는 것이었습니다. 실제로 명세만 읽고 쓴 독립 리더로 파일 바이트를 해석해 엔진의 SQL 답과 맞춰 보는 식으로 검증합니다 — 헤더 CRC 범위, 카탈로그 직렬화, `row_stride` 계산, 페이지 수용량 불변식, B+Tree `max_keys` 공식과 `(key, RID)` 전순서, 8,172바이트를 넘는 LOB 청크 체인, WAL 프레임의 타입별 길이 공식까지 문서에 적힌 그대로 재현됩니다.

드라이버는 **CanonDB 를 전혀 모르는 외부 도구에 붙여서** 확인했습니다. DBeaver 에 JDBC 드라이버만 Generic 으로 등록하면 테이블 · 컬럼 · 인덱스 메타데이터가 올라오고, DBeaver 가 그 메타데이터만으로 `CREATE TABLE` 을 역조립하고, CLOB · BLOB 셀이 내용 그대로 뜨고, `INNER JOIN` + `GROUP BY` + `ORDER BY` 질의가 돌아갑니다. 엔진 → C11 ABI → JNI → JDBC → 남의 GUI 까지 네 겹의 경계가 한 번에 맞물린다는 확인입니다.

[![DBeaver 에서 CanonDB JDBC 드라이버로 조인·집계 질의](https://raw.githubusercontent.com/HyunJoon-1019/CanonDB/main/docs/images/jdbc-08-join-groupby.png)](https://github.com/HyunJoon-1019/CanonDB#외부-도구에서-실제로-붙여-보기-dbeaver--jdbc-42)

적재 11,000행(B+Tree 인덱스 3개 구축 포함) **17,003 rows/sec**(646.93 ms), B+Tree 포인트 조회 `p50=0.008 ms`, `10k × 1k` HashJoin + GroupBy 집계 `p50=3.419 ms`. ctest 21 케이스가 Windows · Linux · macOS Debug · Release 에서 통과하고, 다중 스레드 트랜잭션 스트레스 테스트를 Clang ThreadSanitizer 빌드로 함께 돌립니다.

## Canon Studio — 엔진이 디스크에 무엇을 썼는지 보는 도구

[![Canon Studio](https://github.com/HyunJoon-1019/CanonStudio/actions/workflows/protocol.yml/badge.svg)](https://github.com/HyunJoon-1019/CanonStudio/actions/workflows/protocol.yml) · [저장소](https://github.com/HyunJoon-1019/CanonStudio) · Electron · React · TypeScript

쿼리를 돌리는 도구가 아니라 **CanonDB 가 디스크에 무엇을 썼는지 보는 도구**입니다. 8KB 페이지를 바이트 단위로 펼쳐 영역별로 색칠하고, B+Tree 노드를 타고 내려가고, WAL 프레임을 훑고, 크래시 복구를 일부러 유발해 전후를 비교합니다. 핵심은 **베이스라인 대비 8KB 바이너리 diff** 로, 작업 전 페이지를 고정해 두고 8,192바이트 중 바뀐 바이트만 오프셋과 함께 짚어줍니다. CRC 필드 하나나 슬롯 비트 하나가 틀려도 테스트는 통과하는데 복구만 깨지는 종류의 버그를 잡으려고 만들었습니다.

엔진은 Electron 프로세스에 적재하지 않고 **별도 프로세스**로 띄워 줄 단위 JSON 으로 통신합니다. 크래시 복구를 유발하는 기능이 앱을 함께 끌고 내려가지 않게 하려는 선택이었고, Electron 버전마다 네이티브 ABI 를 재빌드하는 문제도 함께 피했습니다. Monaco 기반 SQL 편집기에 CanonDB 전용 토크나이저와 실시간 린팅(미지 테이블 · 컬럼, 고정 폭 규칙 위반)을 붙였고, UI 는 한국어 · 영어를 런타임에 전환합니다.

## ChronoStore — C++20 임베디드 시계열·로그 스토리지 엔진

[![ChronoStore](https://github.com/HyunJoon-1019/ChronoStore/actions/workflows/ci.yml/badge.svg)](https://github.com/HyunJoon-1019/ChronoStore/actions/workflows/ci.yml) · [저장소](https://github.com/HyunJoon-1019/ChronoStore) *(100% 오픈소스)*

CanonDB 보다 먼저 만든 시계열 저장 엔진입니다. 디스크 포맷(`.tsseg`) · WAL · 인덱스 · 압축을 직접 설계했고, Gorilla Delta-of-Delta 타임스탬프와 **bit-exact `double` XOR 압축**을 구현했습니다. 압축은 "거의 맞음" 이 통하지 않는 영역이라 — 복원된 `double` 이 원본과 1비트라도 다르면 틀린 것이라 — 가장 깐깐하게 테스트한 부분입니다. CRC-32 기반 WAL 크래시 테일 복구와 `mmap` 기반 Zero-Copy 범위 조회, 순수 C11 ABI 를 함께 제공합니다.

배치 적재 100만 포인트(100 시리즈) **3,563,130 points/sec**(0.281 s, 압축률 2.43x), 단일 시리즈 3.6k 포인트 범위 조회 `p50=0.190 ms`. GoogleTest 29건 + C11 ABI 테스트 1건이 Debug · Release 에서 통과합니다.

---

# 2. 제약 안에서의 시스템 프로그래밍

"무엇을 만들까" 보다 **"무엇을 쓸 수 없는가"** 가 설계를 결정한 것들입니다.

## Sentinel — Header-only C++ 크래시 포렌식

[![Sentinel](https://github.com/HyunJoon-1019/Sentinel/actions/workflows/integrity.yml/badge.svg)](https://github.com/HyunJoon-1019/Sentinel/actions/workflows/integrity.yml) · [저장소](https://github.com/HyunJoon-1019/Sentinel) · Windows · macOS

크래시가 나면 어느 스레드가 어떤 메모리 객체 때문에 죽었는지, **할당 → 해제 → 크래시** 생명주기를 스택 트레이스와 함께 리포트로 남깁니다. Use-After-Free · Double Free · 버퍼 오버플로 · 크로스 스레드 해제 · 데드락을 탐지하고, 결과를 텍스트 · JSON · Graphviz DOT 세 형식으로 출력합니다.

제약이 설계를 다 정했습니다. 크래시 핸들러 안에서는 `malloc` 도 `printf` 도 쓸 수 없어서 async-signal-safe 라이터를 따로 만들었고, 모든 `new`/`delete` 를 뮤텍스로 추적하면 프로그램이 직렬화되므로 할당 테이블을 lock-free 로 구현했습니다.

## SecurityKit — C++17 크로스플랫폼 보안 유틸리티

[![SecurityKit](https://github.com/HyunJoon-1019/SecurityKit/actions/workflows/headers.yml/badge.svg)](https://github.com/HyunJoon-1019/SecurityKit/actions/workflows/headers.yml) · [저장소](https://github.com/HyunJoon-1019/SecurityKit)

패스워드 저장, 파일 암호화, 토큰 발급, 감사 로그처럼 애플리케이션이 직접 다뤄야 하는 보안 기능을 20개 모듈로 묶었습니다. 암호 primitive 는 Mbed TLS 4.1.0 의 PSA Crypto API 에 맡기고, PSA 에 없는 Argon2id 와 bcrypt 는 RFC 9106 과 OpenBSD 구현을 보고 직접 작성했습니다. 패스워드를 받는 모든 API 가 `SecureString` 을 요구해, 호출부가 평문을 `std::string` 에 담아 두면 타입 단계에서 걸립니다.

여기서 배운 게 가장 많았습니다. 검증은 **외부에서 공표된 벡터로만** 판정합니다. 자기가 만든 해시를 자기가 다시 읽는 왕복 테스트는 구현이 표준과 전혀 다른 값을 내도 전부 통과하기 때문입니다 — 직접 쓴 Argon2id 와 bcrypt 가 실제로 그 상태였고, 표준 벡터를 넣고 나서야 드러났습니다. 지금은 119건이 Release · Debug 양쪽에서 통과하고, 기대값 자체도 CI 가 파이썬으로 다시 계산해 대조합니다(Argon2 는 독립 구현을 함께 넣어 RFC 9106 공표 벡터부터 스스로 검증합니다).

## PulseGrid — C++20 WebAssembly 브라우저 로그 분석기

[![PulseGrid](https://github.com/HyunJoon-1019/PulseGrid/actions/workflows/ci.yml/badge.svg)](https://github.com/HyunJoon-1019/PulseGrid/actions/workflows/ci.yml) · [저장소](https://github.com/HyunJoon-1019/PulseGrid) · **[라이브 데모](https://hyunjoon-1019.github.io/PulseGrid/)** *(100% 오픈소스)*

로컬 CSV · JSONL · Nginx · 앱 로그 파일을 서버 업로드 없이 브라우저 안에서 바로 분석하는 제로 인스톨 웹 도구입니다. Web Worker 가 파일을 4 MB 청크 단위로 WASM 선형 메모리(`HEAPU8`)에 직접 스트리밍하며, 124 KB `.wasm` 코어가 `StringArena` 인터닝과 컬럼형 배열로 적재한 뒤 Canvas 히스토그램과 60fps 가상 스크롤 그리드로 시각화합니다.

어려운 쪽은 알고리즘이 아니라 **경계**였습니다. JS 힙과 WASM 선형 메모리 사이에서 복사를 만들지 않고, 메인 스레드를 막지 않으면서 수십 MB 를 흘려 넣어야 합니다. 25만 행(33.41 MB) JSONL 기준 **166.6 ms(200.6 MB/s)** 로 컬럼화하고, 전체 텍스트 스캔은 **11.42 ms** 로 순수 JS(`47.43 ms`) 대비 4.15배 빠릅니다. 브라우저에서 바로 눌러 확인하실 수 있습니다.

---

# 3. 규모와 아키텍처

앞의 것들이 깊이였다면, 이쪽은 **넓이와 유지보수성**입니다. 가장 많은 코드와 가장 많은 실제 사용처가 여기 있습니다.

## DBExplorer — 29종 DB를 다루는 크로스플랫폼 관리 도구

[![DBExplorer](https://raw.githubusercontent.com/HyunJoon-1019/DBExplorer/main/docs/images/01-main-ui.png)](https://github.com/HyunJoon-1019/DBExplorer)

Qt 6 기반 멀티 DBMS 도구입니다. 데이터베이스별 기능을 **런타임 로드 플러그인**으로 분리해, 신규 DB 추가가 코어 수정 없이 끝나도록 설계했습니다. 필요한 기반 라이브러리는 직접 만들었습니다.

| 구성 | 역할 | 규모 |
|---|---|---:|
| [**DBExplorer**](https://github.com/HyunJoon-1019/DBExplorer) [![](https://github.com/HyunJoon-1019/DBExplorer/actions/workflows/interfaces.yml/badge.svg)](https://github.com/HyunJoon-1019/DBExplorer/actions/workflows/interfaces.yml) | 본체 · 코어 · DB 플러그인 29종 | 126,299줄 |
| └ DBExplorer-Probe | 27종 DB 3계층 자동 검증 스위트 | 29,364줄 |
| [**JDBCHelper**](https://github.com/HyunJoon-1019/JDBCHelper) [![](https://github.com/HyunJoon-1019/JDBCHelper/actions/workflows/headers.yml/badge.svg)](https://github.com/HyunJoon-1019/JDBCHelper/actions/workflows/headers.yml) | JNI 브리지 + 내장 JVM + SSH 터널링 | 78,732줄 |
| [**DBExplorerUI**](https://github.com/HyunJoon-1019/DBExplorerUI) [![](https://github.com/HyunJoon-1019/DBExplorerUI/actions/workflows/headers.yml/badge.svg)](https://github.com/HyunJoon-1019/DBExplorerUI/actions/workflows/headers.yml) | Qt 컴포넌트 라이브러리 42종 | 23,289줄 |
| [**FileDBHelper**](https://github.com/HyunJoon-1019/FileDBHelper) [![](https://github.com/HyunJoon-1019/FileDBHelper/actions/workflows/headers.yml/badge.svg)](https://github.com/HyunJoon-1019/FileDBHelper/actions/workflows/headers.yml) | DuckDB 기반 Parquet 입출력 | 5,312줄 |
| | | **263,000줄** |

공개 저장소에는 **실행 화면 · 아키텍처 인터페이스 · API 헤더 · 문서 · 테스트**를 올려두었고, 구현부는 비공개입니다.

## CoreKit — C++17 크로스플랫폼 산업용 유틸리티 프레임워크

[![CoreKit](https://github.com/HyunJoon-1019/CoreKit/actions/workflows/headers.yml/badge.svg)](https://github.com/HyunJoon-1019/CoreKit/actions/workflows/headers.yml) · [저장소](https://github.com/HyunJoon-1019/CoreKit)

업무용 데스크톱/서버 애플리케이션이 매번 다시 만들게 되는 기반 기능을 12개 모듈로 묶었습니다. 네트워크 모듈이 가장 큰데(13,286줄) ACME 인증서 자동 발급, mDNS 장비 탐색, NAT 포트 매핑, HTTP/WebSocket 서버·클라이언트, SMTP까지 들어 있습니다.

오류는 예외 대신 `Result<T>` 로 돌려 C ABI 경계를 안전하게 넘기고, 모든 모듈이 `IModule` 공통 수명주기를 따릅니다. 검증 테스트는 GoogleTest 기반 33개 스위트 174개 케이스로 전부 통과하며, 네트워크는 실제로 서버를 띄워 통신시키는 통합 테스트를 포함합니다. AddressSanitizer 를 켠 Debug 빌드에서도 같은 174개가 통과합니다.

---

## 작업의 성격

**"테스트가 통과한다" 를 믿지 않기** — 같은 실수를 두 프로젝트에서 서로 다른 모습으로 만났습니다. SecurityKit 에서는 직접 쓴 Argon2id 가 왕복 테스트를 전부 통과하면서 표준과 다른 값을 내고 있었고, CanonDB 에서는 `FROM a LEFT JOIN b` 의 `LEFT` 가 테이블 별칭으로 삼켜져 조용히 `INNER JOIN` 으로 처리되고 있었습니다. 둘 다 문법 오류도 없고 결과도 그럴듯해서 호출부는 알 수 없습니다. 그래서 지금은 **판정 기준을 구현 밖에 두는 쪽**으로 작업합니다 — 외부 공표 벡터, 바이트 단위 공개 명세, 그 명세만 읽고 쓴 독립 파서, 미지원 기능의 명시적 거부.

**플러그인 아키텍처** — 29개 DB가 각각 독립 DLL로 빌드되어 `QPluginLoader` 로 로드됩니다. 플러그인이 구현할 계약은 팩토리 메서드 17개짜리 인터페이스 하나인데, 그중 **필수는 4개뿐이고 나머지는 `nullptr` 기본 구현**입니다. ASH 모니터처럼 Oracle 계열에만 있는 기능은 해당 플러그인만 구현하고, 코어는 반환값으로 메뉴 노출을 결정합니다. SQLite 같은 경량 DB도 같은 인터페이스로 붙습니다.

**C ABI 설계** — 공개 함수 전부 `noexcept`, 객체 포인터 대신 64비트 핸들을 반환합니다. C++ 예외가 모듈 경계를 넘지 않으므로 C#(P/Invoke)·Python(ctypes) 바인딩이 추가 래퍼 없이 붙습니다. CI가 매 푸시마다 공개 헤더를 **순수 C11로 컴파일해** 이 계약이 깨지지 않았는지 검증합니다.

**국산 DBMS 커버리지** — Altibase · Tibero · CUBRID · Goldilocks · SunDB · MachBase 를 Oracle · SAP HANA · Snowflake · BigQuery 와 동일한 인터페이스로 다룹니다. 국내 현장은 Oracle 과 국산 DB 가 섞여 있는데 보통 도구를 따로 써야 합니다.

**테스트를 도구로 만들기** — 27종 DB를 Unit / Smoke / GUI 3계층으로 검증하는 전용 하네스를 별도로 만들었습니다. GUI 계층은 플러그인을 실제로 로드해 offscreen 위젯을 띄우고 셀 텍스트까지 확인합니다. 헤드리스 CLI 와 Markdown 리포트를 지원해 CI 에 그대로 물릴 수 있습니다.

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
