# [DB 공부 2] MS-SQL과 Oracle 문법 차이

이 솔루션은 두 가지 DB 엔진을 모두 지원하므로, 같은 결과도 DB에 따라 다르게 써야 할 때가 있습니다. 가장 자주 쓰이는 차이점 위주로 정리합니다.

---

## 1. 날짜 처리 (가장 많이 다름)

현재 날짜와 시간을 가져올 때:
*   **MS-SQL:** `SELECT GETDATE()`
*   **Oracle:** `SELECT SYSDATE FROM DUAL` (오라클은 반드시 `FROM` 절이 필요함)

날짜를 문자열로 바꿀 때 (YYYYMMDD):
*   **MS-SQL:** `CONVERT(VARCHAR(10), GETDATE(), 112)`
*   **Oracle:** `TO_CHAR(SYSDATE, 'YYYYMMDD')`

---

## 2. 널(NULL) 값 처리

데이터가 없을 때 기본값을 채워주는 함수:
*   **MS-SQL:** `ISNULL(컬럼명, '기본값')`
*   **Oracle:** `NVL(컬럼명, '기본값')`

---

## 3. 문자열 합치기

*   **MS-SQL:** `컬럼1 + 컬럼2` (더하기 기호 사용)
*   **Oracle:** `컬럼1 || 컬럼2` (파이프 기호 사용) 또는 `CONCAT(컬럼1, 컬럼2)`

---

## 4. 실전 예시 (공통 쿼리 작성법)

솔루션 코드(`GetData.cs`)를 보면 아래와 같은 구조가 자주 나옵니다.

```csharp
if (DataAccess.DBtype == "1") // SQL Server일 때
{
    query = "SELECT TOP 1 NAME FROM MSTEMBS"; 
}
else if (DataAccess.DBtype == "2") // Oracle일 때
{
    query = "SELECT NAME FROM MSTEMBS WHERE ROWNUM = 1";
}
```
*   **설명:** "데이터 1개만 가져와"라는 명령도 SQL은 `TOP 1`을 쓰고, Oracle은 `ROWNUM = 1`을 써야 합니다. 엔진 타입에 따라 쿼리를 따로 만드는 이유입니다.

---

## 5. 학습 팁
*   구글에 검색할 때 **"MS-SQL Oracle 차이"** 또는 **"MSSQL NVL 대응"** 처럼 검색하면 두 DB의 변환 문법을 쉽게 찾을 수 있습니다.
