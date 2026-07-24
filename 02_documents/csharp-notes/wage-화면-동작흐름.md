# WAGE 폼(화면) 데이터 동작 흐름 분석

SILKWG06 솔루션에서 대부분의 데이터 입력/조회 화면(예: `WAGE1100` 폴더의 `WAGE1110.cs`)은 다음과 같은 표준화된 흐름으로 동작합니다. C#의 `DataSet`과 `DataRow`를 적극적으로 활용하여 메모리 상에서 데이터를 조작한 후, DB로 한 번에 밀어넣는(Update) 방식입니다.

## 1. 조회 (데이터 불러오기 및 화면 바인딩)
폼이 로드되거나 '조회' 버튼을 누르면, DB에서 데이터를 가져와 화면(Grid 등)에 뿌려줍니다.
```csharp
// 1. DataFuns 클래스의 메서드(GetMSTCOMM_SEARCHDatas 등)를 호출
// 내부적으로 DB 프로시저를 실행하여 데이터를 조회합니다.
df.GetMSTCOMM_SEARCHDatas(ref ds, "검색조건1", "검색조건2", ...);

// 2. 조회된 결과가 담긴 DataSet(ds)의 특정 테이블을 화면의 그리드(grd)에 바인딩
grd.DataSource = ds.Tables["MSTCOMM_SEARCH"];
```

## 2. 편집 (메모리 상의 데이터 조작)
사용자가 화면에 값을 입력하고 '저장'을 누르면(`btn_save_Click`), 즉시 DB에 쿼리를 날리지 않고 **먼저 메모리(DataSet)의 값을 변경**합니다. 이는 `Common_save` 메서드에서 주로 이루어집니다.

이 화면(WAGE1100)의 경우 왼쪽 메뉴(사업부, 부서, 직급 등)에 따라 **저장해야 할 DB 테이블 이름(`SaveDBName`)이 계속 바뀌기 때문에**, 하나의 함수 안에서 여러 테이블의 데이터를 꼼꼼히 분기 처리(If문)하여 메모리에 담는 과정을 거칩니다.

```csharp
private void Common_save(string SaveDBName, ref DataSet ds)
{
    DataRow hrow; // 조작할 행(Row)

    // [1단계] 공통 항목 기본 세팅
    if (_Flag == "C")  // 신규 추가일 경우
    {
        hrow = ds.Tables[SaveDBName].NewRow(); // 메모리에 빈 행 생성
        hrow["CODE"] = txt_code.Text.Trim();
        // ... 이름 등 공통 항목 채우기
    }
    else // 기존 데이터 수정일 경우
    {
        // Select()[0]으로 배열 중 첫 번째 "행(Row)" 자체를 가져옵니다.
        hrow = ds.Tables[SaveDBName].Select("CODE = '" + code_gubn + "'")[0];
        // ... 이름 등 공통 항목 덮어쓰기
    }
    
    // [2단계] 저장할 테이블(DB이름)에 따라 개별 항목 다르게 입력
    // 각 메뉴마다 화면에서 입력받는 항목이 다르므로 If문으로 분기합니다.
    if (SaveDBName == "MSTGLOV") // 사업부인 경우
    {
        hrow["GLOVOWER"] = txt_ower.EditValue; // 대표자명
        hrow["GLOVUPTE"] = txt_upte.EditValue; // 업태
        // ...
    }
    if (SaveDBName == "MSTDEPR") // 부서인 경우
    {
        hrow["DEPRGUBN"] = " ";
    }
    // ... (직급, 은행 등등 계속 이어짐)

    // [3단계] 신규 추가/수정 상태 마무리지기 (메모리 조작의 끝!)
    if (hrow[psty].ToString() == "")  // 신규 데이터라는 뜻
    {
        hrow[indt] = gd.GetNow(); // 입력시간
        hrow[psty] = "A";         // 상태값을 'A' (Add)로 세팅

        // ★ 드디어 메모리 덩어리(DataSet)에 이 새 행을 쏙 집어넣습니다! ★
        ds.Tables[SaveDBName].Rows.Add(hrow);
    }
    else // 기존 수정 데이터라면
    {
        hrow[updt] = gd.GetNow(); // 수정시간
        hrow[psty] = "U";         // 상태값을 'U' (Update)로 세팅
        // (수정일 때는 이미 DataSet 안에 행이 들어있으므로 Rows.Add를 하지 않음)
    }

    // --- 여기까지 DB에는 아무런 변화도 없습니다. 오직 C# 메모리 조작 완료! ---

    // [4단계] 진짜 DB 일괄 반영 (setUpdate)
    // 1. 수정된 DataSet과 반영할 테이블 이름을 배열로 지정
    string[] tableNames = new string[] { SaveDBName };

    // 2. DbCmd_WAGE 객체 생성 (솔루션 공통 DB 처리 클래스)
    SilkRoad.DbCmd_WAGE.DbCmd_WAGE cmd = new SilkRoad.DbCmd_WAGE.DbCmd_WAGE();

    // 3. ⭐️ 핵심: setUpdate 메서드 호출 ⭐️
    int outVal = cmd.setUpdate(ds, tableNames, null);

    if (outVal > 0)
    {
        MessageBox.Show("해당 데이터가 저장되었습니다.");
    }
}
```

## 3. 저장 원리 파헤치기 (`setUpdate`의 비밀)
우리가 직접 `INSERT INTO ...` 나 `UPDATE ... SET ...` 같은 SQL 문을 쓰지 않았는데 어떻게 저장이 될까요?

1. 앞서 `Rows.Add(hrow)`로 추가한 행은 DataSet 내부적으로 **"나는 새로 추가된(Added) 상태야"** 라는 꼬리표가 붙습니다.
2. `Select()`로 기존 행을 찾아서 값을 덮어씌운 행은 **"나는 수정된(Modified) 상태야"** 라는 꼬리표가 붙습니다.
3. [4단계]의 `cmd.setUpdate(ds, ...)`가 실행되면 C#의 백그라운드 기능(`SqlDataAdapter`)이 DataSet을 싹 훑어보면서 **"꼬리표가 붙은 행(수정되거나 추가된 행)"만 찾아서 자동으로 INSERT/UPDATE 쿼리를 만들어 DB에 날려줍니다.**

이 덕분에 개발자는 화면에서 값을 읽어 DataSet의 DataRow에 쏙쏙 넣어주기만 하면, 복잡한 쿼리 작성 없이 저장 로직을 완성할 수 있습니다.

## 요약 정리
1. **DataFuns (`df`)**: DB 프로시저 실행 -> `DataSet` 생성
2. **UI 바인딩**: `DataSet` -> `Grid` (조회)
3. **DataRow 편집 (`Common_save`)**: 신규(`NewRow`) 또는 수정(`Select`), `PSTY`로 상태 구분.
4. **DBUpdate (`setUpdate`)**: 편집된 `DataSet`을 `SqlDataAdapter` 등을 통해 DB에 일괄 저장.

이러한 구조는 화면단(UI) 코드와 DB 접근 코드를 분리하는 전형적인 ADO.NET 비연결형(Disconnected) 데이터 처리 패턴입니다.

---

## 부록: 기초코드 테이블명 동적 생성 및 4자리 영문 코드의 의미

`WAGE1110` 폼은 단일 화면에서 여러 종류의 기초 데이터(사업부, 부서, 직급 등)를 한 번에 관리하는 "종합 기초코드 관리 화면"입니다.

### 1. `SaveDBName`은 어떻게 결정되는가?
사용자가 화면 왼쪽의 메뉴(그리드)에서 특정 항목을 클릭한 뒤 '저장' 버튼을 누르면, **선택된 메뉴의 `CODE` 값 앞에 "MST"를 붙여서** 동적으로 저장할 테이블 이름(`dbname`)을 만듭니다.

```csharp
// btn_save_Click 이벤트 내부
if (grdv_menu.GetFocusedDataRow()["CODE"].ToString() == "BANK")
{
    dbname = "MSTBANC"; // BANK만 예외적으로 BANC로 처리
}
else
{
    // 예: 메뉴에서 부서(DEPR)를 선택했다면 dbname은 "MSTDEPR"이 됨
    dbname = "MST" + grdv_menu.GetFocusedDataRow()["CODE"].ToString();
}

// 이렇게 만들어진 테이블 이름이 Common_save 함수의 SaveDBName 파라미터로 넘어갑니다.
Common_save(dbname, ref ds);
```

### 2. 주요 4자리 영문 코드 (마스터 테이블 접미사)
각 코드는 `MST` 뒤에 붙어 실제 DB 테이블명(`MSTGLOV`, `MSTDEPR` 등)이 됩니다.

*	**GLOV**	: 사업부 (Global)
*   	**DEPR**	: 부서 (Department)
*   	**SITE**	: 현장 (Site - 건설/파견 등)
*   	**POSI**	: 직위 (Position)
*    	**JDEF**	: 직무 (Job Definition)
*   	**JONG**	: 직종 (Job Type)
*   	**GRAD**	: 직급 (Grade)
*   	**BANC**	: 은행 (Bank)
*   	**BKCD**	: 금융기관 (Bank Code)
*   	**GNMU**	: 근무조 (근무 - 한국어 발음 이니셜)
*   	**TJYG**	: 퇴직연금사 (퇴직연금 - 한국어 발음 이니셜)
*   	**USDF**	: 사용자정의 (User Defined - 회사가 임의로 쓸 수 있는 예비 코드)
