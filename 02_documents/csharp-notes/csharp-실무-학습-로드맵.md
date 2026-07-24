# 🚀 C# ERP 개발자 맞춤 역량 강화 로드맵 (5일 & 4단계)

> **목적**: 무작정 복사-붙여넣기식 개발에서 벗어나, C#의 언어적 원리와 솔루션(SILKWG06)의 데이터 흐름을 명확히 이해하고 **스스로 코드를 분석 및 수정할 수 있는 C# ERP 개발자**로 성장하기 위한 가이드입니다.

---

## 📌 4대 학습 단계 및 커리큘럼 개요

```
[1단계] C# 핵심 주춧돌 & WinForms 구조 (Day 1)
   └── 클래스, partial class, 상속(BaseForm), 인터페이스, Event & Delegate

[2단계] ERP 데이터 연결고리 & DB 프로시저/FoxPro 연동 (Day 2)
   └── ADO.NET vs ORM, DataTable/DataRowState, DB 저장 프로시저(SP) 및 FoxPro(DBF) 연동

[3단계] 레거시 소스 분석 & VS 디버깅/DLL 분석 (Day 3)
   └── F9~F11 디버깅 5총사, '코드가 안 보이는 DLL(메타데이터)' 디컴파일 분석, Call Stack 추적

[4단계] AI 과외선생님 활용법 & 실무 독립 (Day 4~Day 5)
   └── AI 활용한 코드 역설계(Reverse Engineering), 예외처리 & 리팩토링, 실무 개발 체크리스트
```

---

## 📅 일자별 상세 커리큘럼

### 🔹 Day 1 (1단계): C# 핵심 주춧돌 & WinForms 구조
- **학습 목표**: C# 문법의 핵심 개념이 WinForms ERP 화면에서 어떻게 사용되는지 이해한다.
- **주요 내용**:
  1. **클래스(Class)와 partial class**: WinForms의 `Form.cs`와 `Form.Designer.cs` 분리 원리.
  2. **상속(Inheritance)과 BaseForm**: 공통 폼 상속 구조와 버튼/이벤트 공통화.
  3. **인터페이스(Interface)와 다형성(Polymorphism)**: 공통 데이터 처리 인터페이스의 역할.
  4. **이벤트(Event) & 딜리게이트(Delegate)**: WinForms Event Handler 매핑 방식 (`+=`).

---

### 🔹 Day 2 (2단계): ERP 데이터 연결고리 & DB 프로시저(SP) / FoxPro 연동
- **학습 목표**: DB 저장 프로시저(SP)와 DataTable, FoxPro(DBF) 레거시 DB 연결을 이해한다.
- **주요 내용**:
  1. **DB 저장 프로시저 (Stored Procedure, SP) 란?**:
     - C# 코드에서 `EXEC USP_WAGE32R0` 형태로 호출하지만 내부 코드가 DB에 숨어있는 이유.
     - C#에서 SP를 호출할 때 매개변수(Parameter)를 전달하고 결과(DataTable)를 받는 과정.
  2. **DataTable & DataRowState 핵심 (★매우 중요★)**:
     - `DataRowState` (`Unchanged`, `Added`, `Modified`, `Deleted`)에 따른 DB CUD 처리 원리.
  3. **Visual FoxPro (DBF) 간단 이해**:
     - FoxPro DBF 데이터 파일의 특징 및 MS-SQL 프로시저/쿼리와의 차이점.
     - C# OLEDB/ODBC 연결 문자열과 데이터 연동 원리.

---

### 🔹 Day 3 (3단계): 황금 소스 분석 & 디버깅 / 코드가 안 보이는 DLL 파헤치기
- **학습 목표**: 디버거 단축키를 익히고, 코드가 공개되지 않은 DLL을 디컴파일하여 내부 흐름을 파악한다.
- **주요 내용**:
  1. **디버깅 5총사 단축키 완전 지배**:
     - `F9` (중단점), `F10` (Step Over), `F11` (Step Into), `Shift+F11` (Step Out), `F12` (정의로 이동)
  2. **"코드가 안 보이는 DLL" 분석법 (★신규 추가★)**:
     - **C# 컴파일된 DLL (`SilkRoad.DataProc.dll` 등)**: F12를 눌렀을 때 `[메타데이터]`만 나올 때 Visual Studio 내장 디컴파일러(Decompiler) 또는 ILSpy로 C# 소스 되살려 보기.
     - **외부 Native DLL (`[DllImport]` / C/C++ DLL)**: 암호화, 연동 모듈 등 C# 밖의 DLL을 연동하는 P/Invoke 매커니즘 이해.
  3. **Call Stack(호출 스택) & Immediate Window(직접 실행 창)** 활용.

---

### 🔹 Day 4~5 (4단계): AI를 '과외 선생님'으로 활용 & 실무 독립 선언
- **학습 목표**: AI에게 프로시저나 DLL 동작 원리를 질문하여 이해하고 스스로 코드를 다루는 능력을 기른다.
- **주요 내용**:
  1. **AI 과외선생님 프롬프팅**:
     - "이 DB 프로시저(SP)에서 받아오는 DataTable을 C#에서 어떻게 DataGrid에 바인딩하는지 설명해줘."
  2. **안전한 예외 처리 (Try-Catch) & 트랜잭션**:
     - DB 프로시저 실행 실패 시 C# 트랜잭션 롤백 처리.
  3. **신입 ERP 개발자 맞춤 셀프 체크리스트**:
     - [ ] 호출하는 DB 프로시저(SP)의 입력 매개변수와 반환값 확인
     - [ ] 참조된 DLL이 C# DLL인지, Native DLL인지 구별할 수 있는가?
     - [ ] 디버그 중단점으로 프로시저 호출 직전 데이터 형태를 확인했는가?

---

## 📁 매일 학습 일지 작성 규칙 (`현우_md` 폴더)
- 파일명 형식: `YY-MM-DD.md` (예: `26-07-20.md`)
