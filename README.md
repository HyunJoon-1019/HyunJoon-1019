# 오현준 (HyunJoon Oh)

**C++ 개발자** — 데이터베이스 도구와 크로스플랫폼 네이티브 라이브러리를 만듭니다.

Windows · macOS · Linux 에서 동작하는 라이브러리를 설계하고, 다른 언어에서 가져다 쓸 수 있도록 C ABI 경계를 긋는 일을 주로 합니다.

---

## 공개 프로젝트

DBMS 관리 도구를 만들기 위해 직접 설계·구현한 라이브러리 3종입니다.
공개 저장소에는 **API 헤더 · 문서 · 테스트 · 샘플**을 올려두었고, 구현부는 비공개입니다.

| 프로젝트 | 설명 | 규모 |
|---|---|---|
| **[JDBCHelper](https://github.com/HyunJoon-1019/JDBCHelper)** [![](https://github.com/HyunJoon-1019/JDBCHelper/actions/workflows/headers.yml/badge.svg)](https://github.com/HyunJoon-1019/JDBCHelper/actions/workflows/headers.yml) | C/C++에서 **29종 DB**에 접속하는 JNI 브리지. JVM 내장으로 Java 설치 불필요 | C++ 78,700줄 · C ABI 320개 함수 |
| **[DBExplorerUI](https://github.com/HyunJoon-1019/DBExplorerUI)** [![](https://github.com/HyunJoon-1019/DBExplorerUI/actions/workflows/headers.yml/badge.svg)](https://github.com/HyunJoon-1019/DBExplorerUI/actions/workflows/headers.yml) | Qt 기반 DBMS 도구 UI 라이브러리. 컴포넌트 **42종** | C++ 23,300줄 · 단위 테스트 22개 |
| **[FileDBHelper](https://github.com/HyunJoon-1019/FileDBHelper)** [![](https://github.com/HyunJoon-1019/FileDBHelper/actions/workflows/headers.yml/badge.svg)](https://github.com/HyunJoon-1019/FileDBHelper/actions/workflows/headers.yml) | DuckDB 기반 Parquet 읽기/쓰기. 단일 C ABI로 C#·Python에서도 사용 | C++ 5,300줄 · API 19개 |

[![DBExplorerUI 샘플 애플리케이션](https://raw.githubusercontent.com/HyunJoon-1019/DBExplorerUI/main/docs/images/01-sql-editor.png)](https://github.com/HyunJoon-1019/DBExplorerUI)

<sub>DBExplorerUI 샘플 애플리케이션 — SQL 에디터, 스키마 트리, 속성 그리드, 로그·터미널 패널</sub>

---

## 작업의 성격

**국산 DBMS 커버리지** — Altibase · Tibero · CUBRID · Goldilocks · SUNDB · Machbase 를 Oracle · SAP HANA · Snowflake · BigQuery 와 동일한 인터페이스로 다룹니다. 어댑터 패턴으로 DB별 차이(페이지네이션 문법, 타입 매핑, 메타데이터 질의)를 격리해, 상위 API는 DB 종류와 무관하게 유지됩니다.

**C ABI 설계** — 공개 함수 전부 `noexcept`, 객체 포인터 대신 64비트 핸들을 반환합니다. C++ 예외가 모듈 경계를 넘지 않으므로 C#(P/Invoke)·Python(ctypes) 바인딩이 추가 래퍼 없이 붙습니다. CI가 매 푸시마다 공개 헤더를 **순수 C11로 컴파일해** 이 계약이 깨지지 않았는지 검증합니다.

**MFC → Qt 마이그레이션** — DBExplorerUI의 모든 컴포넌트에 대응하는 MFC 클래스를 문서에 매핑해 두었습니다. 레거시 Windows 데스크톱 코드를 크로스플랫폼으로 옮기는 경로를 설계한 결과물입니다.

**검증 가능한 상태로 공개** — 헤더 125개가 독립 컴파일되는지 CI로 확인합니다. 다른 헤더를 먼저 포함할 필요가 없고 include guard가 제대로 걸려 있다는 뜻이며, 라이브러리를 쓰는 쪽이 포함 순서를 고민하지 않아도 됩니다.

---

## 기술 스택

```
언어      C++17/20 · C · Java
UI        Qt 6 · MFC · Scintilla
데이터    JDBC · DuckDB · Parquet · Apache Arrow
빌드      CMake · MSVC · Clang · GCC · GitHub Actions
플랫폼    Windows · macOS (Intel/Apple Silicon) · Linux
```

---

<sub>공개 저장소의 코드는 열람과 기술 검토 목적으로 제공됩니다. 구현부 열람이나 상세한 내용이 필요하시면 이슈로 남겨주세요.</sub>
