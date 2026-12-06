# 오현준 (HyunJoon Oh)

**C++ 개발자** — 데이터베이스 도구와 크로스플랫폼 네이티브 라이브러리를 만듭니다.

Windows · macOS · Linux 에서 동작하는 라이브러리를 설계하고, 다른 언어에서 가져다 쓸 수 있도록 C ABI 경계를 긋는 일을 주로 합니다.

---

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

---

## 그 밖에

**[CoreKit](https://github.com/HyunJoon-1019/CoreKit)** [![](https://github.com/HyunJoon-1019/CoreKit/actions/workflows/headers.yml/badge.svg)](https://github.com/HyunJoon-1019/CoreKit/actions/workflows/headers.yml) — C++17 크로스플랫폼 산업용 유틸리티 프레임워크

업무용 데스크톱/서버 애플리케이션이 매번 다시 만들게 되는 기반 기능을 12개 모듈로 묶었습니다. 네트워크 모듈이 가장 큰데(13,286줄) ACME 인증서 자동 발급, mDNS 장비 탐색, NAT 포트 매핑, HTTP/WebSocket 서버·클라이언트, SMTP까지 들어 있습니다.

오류는 예외 대신 `Result<T>` 로 돌려 C ABI 경계를 안전하게 넘기고, 모든 모듈이 `IModule` 공통 수명주기를 따릅니다. 검증 테스트는 GoogleTest 기반 33개 스위트 174개 케이스로 전부 통과하며, 네트워크는 실제로 서버를 띄워 통신시키는 통합 테스트를 포함합니다. AddressSanitizer 를 켠 Debug 빌드에서도 같은 174개가 통과합니다.

**[Sentinel](https://github.com/HyunJoon-1019/Sentinel)** [![](https://github.com/HyunJoon-1019/Sentinel/actions/workflows/integrity.yml/badge.svg)](https://github.com/HyunJoon-1019/Sentinel/actions/workflows/integrity.yml) — Header-only C++ 크래시 포렌식 라이브러리 (Windows · macOS)

크래시가 나면 어느 스레드가 어떤 메모리 객체 때문에 죽었는지, **할당 → 해제 → 크래시** 생명주기를 스택 트레이스와 함께 리포트로 남깁니다. Use-After-Free · Double Free · 버퍼 오버플로 · 크로스 스레드 해제 · 데드락을 탐지하고, 결과를 텍스트 · JSON · Graphviz DOT 세 형식으로 출력합니다.

크래시 핸들러 안에서는 `malloc` 도 `printf` 도 쓸 수 없기 때문에 async-signal-safe 라이터를 따로 만들었고, 모든 `new`/`delete` 를 뮤텍스로 추적하면 프로그램이 직렬화되므로 할당 테이블을 lock-free 로 구현했습니다.

**[SecurityKit](https://github.com/HyunJoon-1019/SecurityKit)** [![](https://github.com/HyunJoon-1019/SecurityKit/actions/workflows/headers.yml/badge.svg)](https://github.com/HyunJoon-1019/SecurityKit/actions/workflows/headers.yml) — C++17 크로스플랫폼 보안 유틸리티 라이브러리

패스워드 저장, 파일 암호화, 토큰 발급, 감사 로그처럼 애플리케이션이 직접 다뤄야 하는 보안 기능을 20개 모듈로 묶었습니다. 암호 primitive 는 Mbed TLS 4.1.0 의 PSA Crypto API 에 맡기고, PSA 에 없는 Argon2id 와 bcrypt 는 RFC 9106 과 OpenBSD 구현을 보고 직접 작성했습니다. 패스워드를 받는 모든 API 가 `SecureString` 을 요구해, 호출부가 평문을 `std::string` 에 담아 두면 타입 단계에서 걸립니다.

검증은 **외부에서 공표된 벡터로만** 판정합니다. 자기가 만든 해시를 자기가 다시 읽는 왕복 테스트는 구현이 표준과 전혀 다른 값을 내도 전부 통과하기 때문입니다 — 직접 쓴 Argon2id 와 bcrypt 가 실제로 그 상태였고, 표준 벡터를 넣고 나서야 드러났습니다. 지금은 119건이 Release · Debug 양쪽에서 통과하고, 기대값 자체도 CI 가 파이썬으로 다시 계산해 대조합니다(Argon2 는 독립 구현을 함께 넣어 RFC 9106 공표 벡터부터 스스로 검증합니다).

**[ChronoStore](https://github.com/HyunJoon-1019/ChronoStore)** [![](https://github.com/HyunJoon-1019/ChronoStore/actions/workflows/ci.yml/badge.svg)](https://github.com/HyunJoon-1019/ChronoStore/actions/workflows/ci.yml) — C++20 임베디드 시계열·로그 스토리지 엔진 *(100% 오픈소스)*

기존 프로젝트가 데이터베이스 연동·관리 도구 중심이었다면, ChronoStore 는 디스크 포맷(`.tsseg`)·WAL·인덱스·압축을 바닥부터 직접 설계한 저장 엔진입니다. Gorilla Delta-of-Delta 타임스탬프와 bit-exact `double` XOR 압축을 구현했고, CRC-32 기반 WAL 크래시 테일 복구와 `mmap` 기반 Zero-Copy 범위 조회, 순수 C11 ABI 를 함께 제공합니다.

배치 적재 100만 포인트(100 시리즈) 기준 **3,563,130 points/sec**(0.281 s, 압축률 2.43x), 단일 시리즈 3.6k 포인트 범위 조회 `p50=0.190 ms` 를 기록하며, GoogleTest 29건 + C11 ABI 테스트 1건 총 30건이 Debug · Release 에서 통과합니다.

**[PulseGrid](https://github.com/HyunJoon-1019/PulseGrid)** [![](https://github.com/HyunJoon-1019/PulseGrid/actions/workflows/ci.yml/badge.svg)](https://github.com/HyunJoon-1019/PulseGrid/actions/workflows/ci.yml) · [라이브 데모](https://hyunjoon-1019.github.io/PulseGrid/) — C++20 WebAssembly 브라우저 대용량 로그·텔레메트리 분석기 *(100% 오픈소스)*

로컬 CSV · JSONL · Nginx · 앱 로그 파일을 서버 업로드 없이 브라우저 안에서 바로 분석하는 제로 인스톨 웹 도구입니다. Web Worker 가 파일을 4 MB 청크 단위로 WASM 선형 메모리(`HEAPU8`)에 직접 스트리밍하며, 124 KB `.wasm` 코어가 `StringArena` 인터닝과 컬럼형 배열로 적재한 뒤 Canvas 히스토그램과 60fps 가상 스크롤 그리드로 시각화합니다.

25만 행(33.41 MB) JSONL 기준 **166.6 ms(200.6 MB/s)** 로 컬럼화하고, 전체 텍스트 스캔은 **11.42 ms** 로 순수 JS(`47.43 ms`) 대비 4.15배 빠릅니다.

**[CanonDB](https://github.com/HyunJoon-1019/CanonDB)** [![](https://github.com/HyunJoon-1019/CanonDB/actions/workflows/ci.yml/badge.svg)](https://github.com/HyunJoon-1019/CanonDB/actions/workflows/ci.yml) — C++20 엄격 고정 폭 스키마 임베디드 RDBMS 엔진 *(100% 오픈소스)*

SQLite의 무설치 단일 파일 임베디드 특성과 RDBMS의 스키마·관계형 연산을 결합하면서, `VARCHAR`·`TEXT`·`BLOB` 같은 가변 길이 타입과 암묵적 형 변환을 완전히 배제한 스토리지 엔진입니다. 8 KB Clock 버퍼 풀, 고정 키 B+Tree 영속 인덱스, `BEGIN` / `COMMIT` / `ROLLBACK` 기반 **MVCC Snapshot Isolation**, 그리고 페이지 델타 기반 **ARIES Redo/Undo WAL**(`.cdb.wal`)을 직접 구현했으며 SQL 실행기(`JOIN`, `GROUP BY`, `ORDER BY`, `EXPLAIN`), REPL CLI, 순수 C11 ABI 를 함께 제공합니다.

11,000행 적재(3개 B+Tree 인덱스 구축 포함) 기준 **16,370 rows/sec**(671.97 ms), B+Tree 포인트 조회 `p50=0.006 ms`, `10k × 1k` HashJoin + GroupBy 집계 `p50=3.442 ms` 를 기록하며, GoogleTest 5건 + C11 ABI 테스트 1건이 Windows · Linux · macOS Debug/Release 에서 통과합니다.

---

## 작업의 성격

**플러그인 아키텍처** — 29개 DB가 각각 독립 DLL로 빌드되어 `QPluginLoader` 로 로드됩니다. 플러그인이 구현할 계약은 팩토리 메서드 17개짜리 인터페이스 하나인데, 그중 **필수는 4개뿐이고 나머지는 `nullptr` 기본 구현**입니다. ASH 모니터처럼 Oracle 계열에만 있는 기능은 해당 플러그인만 구현하고, 코어는 반환값으로 메뉴 노출을 결정합니다. SQLite 같은 경량 DB도 같은 인터페이스로 붙습니다.

**국산 DBMS 커버리지** — Altibase · Tibero · CUBRID · Goldilocks · SunDB · MachBase 를 Oracle · SAP HANA · Snowflake · BigQuery 와 동일한 인터페이스로 다룹니다. 국내 현장은 Oracle 과 국산 DB 가 섞여 있는데 보통 도구를 따로 써야 합니다.

**C ABI 설계** — 공개 함수 전부 `noexcept`, 객체 포인터 대신 64비트 핸들을 반환합니다. C++ 예외가 모듈 경계를 넘지 않으므로 C#(P/Invoke)·Python(ctypes) 바인딩이 추가 래퍼 없이 붙습니다. CI가 매 푸시마다 공개 헤더를 **순수 C11로 컴파일해** 이 계약이 깨지지 않았는지 검증합니다.

**테스트를 도구로 만들기** — 27종 DB를 Unit / Smoke / GUI 3계층으로 검증하는 전용 하네스를 별도로 만들었습니다. GUI 계층은 플러그인을 실제로 로드해 offscreen 위젯을 띄우고 셀 텍스트까지 확인합니다. 헤드리스 CLI 와 Markdown 리포트를 지원해 CI 에 그대로 물릴 수 있습니다.

**MFC → Qt 마이그레이션** — DBExplorerUI 의 모든 컴포넌트에 대응하는 MFC 클래스를 문서에 매핑해 두었습니다. 레거시 Windows 데스크톱 코드를 크로스플랫폼으로 옮기는 경로를 설계한 결과물입니다.

---

## 기술 스택

```
언어      C++17/20 · C · Java · TypeScript
UI        Qt 6 · MFC · Scintilla · React · HTML5 Canvas
데이터    JDBC · DuckDB · Parquet · Apache Arrow · Gorilla TSDB
암호      Mbed TLS 4.x (PSA Crypto) · Argon2 · bcrypt · JWT · ACME
빌드      CMake · Emscripten (WASM) · MSVC · Clang · GCC · GitHub Actions
플랫폼    Windows · macOS (Intel/Apple Silicon) · Linux · WebAssembly
```

---

<sub>공개 저장소의 코드는 열람과 기술 검토 목적으로 제공됩니다. 구현부 열람이나 상세한 내용이 필요하시면 이슈로 남겨주세요.</sub>
