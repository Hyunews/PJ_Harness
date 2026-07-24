# DataProcFunc df3000 클래스 메소드 정리

이 문서는 각 모듈별 `DataProcFunc.cs` 파일 내의 `df3000` 클래스 하위 메소드 중 DB 쿼리를 실행해 결과를 `DataSet`에 담는 메소드들을 정리한 문서입니다.
궁금할 때 **CTRL + F**로 검색하여 유용하게 활용하세요!

## 📂 WAGE3100 모듈

| 메소드명 | 파라미터 | 역할 / 설명 |
| :--- | :--- | :--- |
| `GetINFOBASEDatas` | `ref DataSet ds` | 기본설정(INFOBASE) |
| `GetSYSLINESDatas` | `ref DataSet ds` | 회사기본정보 |
| `GetSEARCH_DEPTDatas` | `DataSet ds` | 부서코드 lookup |
| `GetWAGE_GLOVDatas` | `DataSet ds` | 사업부코드 lookup |
| `GetWAGE_DEPRDatas` | `DataSet ds` | 부서코드 lookup |
| `GetWAGE_JONGDatas` | `DataSet ds` | 직종코드 lookup |
| `GetWAGE_GRADDatas` | `DataSet ds` | 직위코드 lookup |
| `GetSEARCH_MSTEMBSDatas` | `DataSet ds` | 인사기본정보조회 |
| `GetMSTEMBSDatas` | `string sabn, DataSet ds` | 인사기본정보_상세 |
| `GetCHK_MSTUSERDatas` | `string usid, DataSet ds` | 로그인 계정 여부 |
| `GetMSTUSERDatas` | `DataSet ds` | 로그인 테이블 구조 |
| `GetINFOWAGE_3110` | `ref DataSet ds` | 수당,공제,근태설정 |
| `GetGTDD_SDDatas` | `DataSet ds` | - |
| `GetGTDD_LISTDatas` | `string yymm, string[] data, string gubn, string tsdt, DataSet ds` | 월근태항목처리 |
| `GetMSTGTDDDatas` | `string yymm, string sabn, DataSet ds` | - |
| `GetMSTGTDD_3140Datas` | `string[] data, string date_from, string date_to, string out_date, ref DataSet ds` | - |
| `GetMSTGTDD_3120Datas` | `string[] data, string date_from, string date_to, string sum_limit, ref DataSet ds` | - |
| `GetMSTGTMM_3120Datas` | `string[] data, ref DataSet ds` | - |
| `GetWAGE_ENDSDatas` | `string yymm, DataSet ds` | 인사급여 마감 데이터 |
| `GetGTMM_SDDatas` | `DataSet ds` | - |
| `GetGTMM_LISTDatas` | `string yymm, string[] data, string gubn, string tsdt, DataSet ds` | 월근태항목처리 |
| `GetMSTWKGBDatas` | `ref DataSet ds` | - |
| `GetMSTGTMMDatas` | `string yymm, string sabn, DataSet ds` | - |
| `GetMSTGTMMDatas` | `ref DataSet ds, string date` | 월근태관리 저장테이블 |
| `GetMSTGTMM_3170Datas` | `string[] data, string date_yymm, string date_yymmTo, string out_date, ref DataSet ds` | - |
| `GetMSTGTDD_3150Datas` | `string[] data, string date_from, string date_to, string out_date, string gubn, ref DataSet ds` | - |
| `GetMSTGTDD_3160Datas` | `string[] data, string date_from, string date_to, string out_date, int maximum_month_day, ref DataSet ds` | - |
| `GetMSTGTDD_3160_2Datas` | `string date_from, string date_to, ref DataSet ds` | - |
| `GetMSTGTMM_3180Datas` | `string[] data, string date_from, string date_to, string out_date, string gubn, ref DataSet ds` | - |
| `GetMSTGTMM_3190Datas_before` | `string[] data, string date_from, string date_to, string out_date, ref DataSet ds` | - |
| `GetMSTGTMM_3190Datas` | `string[] data, string date_from, string date_to, string out_date, ref DataSet ds` | - |
| `GetMSTGTMM_3190_2Datas` | `string date_from, string date_to, ref DataSet ds` | - |
| `Get3191_SEARCHDatas` | `string[] data, string date_from, string date_to, string out_date, ref DataSet ds` | - |
| `GetMSTGTDD_31D0Datas` | `string[] data, string date_from, string date_to, string out_date, int maximum_month_day, ref DataSet ds` | - |
| `GetMSTGTDD_31D0_2Datas` | `string date_from, string date_to, ref DataSet ds` | - |
| `GetMSTGTMM_31C0Datas` | `string[] data, string date_from, string date_to, string out_date, ref DataSet ds` | - |
| `GetMSTGTMM_31C0_2Datas` | `string date_from, string date_to, ref DataSet ds` | - |
| `GetMSTWGPC_31E0Datas` | `string[] data, ref DataSet ds` | - |
| `GetWAGE31J0_EMBS_Search` | `ref DataSet ds` | 엑셀등록 사원번호와 비교하기 위한 인사기본사항 사번조회. |

## 📂 WAGE3200 모듈

| 메소드명 | 파라미터 | 역할 / 설명 |
| :--- | :--- | :--- |
| `GetSEARCH_DEPTDatas` | `DataSet ds` | 부서코드 lookup |
| `GetWAGE_GLOVDatas` | `DataSet ds` | 사업부코드 lookup |
| `GetWAGE_DEPRDatas` | `DataSet ds` | 부서코드 lookup |
| `GetWAGE_JONGDatas` | `DataSet ds` | 직종코드 lookup |
| `GetWAGE_GRADDatas` | `DataSet ds` | 직위코드 lookup |
| `GetSEARCH_MSTEMBSDatas` | `DataSet ds` | 인사기본정보조회 |
| `GetMSTEMBSDatas` | `string sabn, DataSet ds` | 인사기본정보_상세 |
| `GetCHK_MSTUSERDatas` | `string usid, DataSet ds` | 로그인 계정 여부 |
| `GetMSTUSERDatas` | `DataSet ds` | 로그인 테이블 구조 |
| `GetINFOBASEDatas` | `ref DataSet ds` | 기본설정(INFOBASE) |
| `GetINFOWAGEDatas` | `ref DataSet ds` | 수당,공제,근태설정(INFOWAGE) |
| `GetINFODEFLDatas` | `ref DataSet ds` | 기타설정(INFODEFL) |
| `GetSYSLINESDatas` | `ref DataSet ds` | 회사기본정보 |
| `GetINFOWAGE_3220` | `ref DataSet ds` | 수당,공제,근태설정 |
| `GetMSTWGFXDatas` | `string[] data, string date, string gubn, ref DataSet ds` | 해당사번정보 |
| `GetMSTWGFXDatas` | `ref DataSet ds` | 급상여고정항목 저장테이블 |
| `GetMSTWGFX_excelDatas` | `ref DataSet ds` | 급상여고정항목 엑셀저장테이블 |
| `getINFOGUNSDatas` | `ref DataSet ds` | - |
| `GetFIX_SDDatas` | `DataSet ds` | - |
| `GetWGFX_LISTDatas` | `string[] data, string gubn, string tsdt, DataSet ds` | 고정항목처리 |
| `GetMSTWGFXDatas` | `string sabn, DataSet ds` | - |
| `GetMSTWGTXDatas` | `string[] data, string date, string gubn, ref DataSet ds` | 해당사번정보 |
| `GetMSTWGTXDatas` | `ref DataSet ds` | 급상여고정항목 저장테이블 |
| `GetINFOWAGE_3230` | `ref DataSet ds` | 수당,공제,근태설정 |
| `GetMSTWGPCDatas` | `string[] data, string date, string gubn, ref DataSet ds` | 해당사번정보 |
| `GetWGPC_SDDatas` | `DataSet ds` | - |
| `GetWGPC_LISTDatas` | `string yymm, string sqno, string[] data, string gubn, string tsdt, DataSet ds` | 변동항목처리 |
| `GetMSTWGPCDatas` | `string yymm, string sqno, string sabn, DataSet ds` | - |
| `GetINFOCALC_LOOKUPDatas` | `ref DataSet ds` | 일할계산식(INFOCALC) |
| `GetINFOCALCDatas` | `ref DataSet ds` | 일할계산식(INFOCALC) |
| `GetINFWOAGE_ADatas` | `ref DataSet ds` | 처리수당(INFOWAGE) |
| `GetTrsHjshDatas` | `ref DataSet ds, string sabn` | 휴직사항관리 |
| `GetTrsGjtmDatas` | `ref DataSet ds` | 근로계약외 |
| `GetMstGfsmDatas` | `ref DataSet ds` | * 신가병원 : 주계약 연봉관리 |
| `GetTmpDataTable` | `ref DataSet ds, string qry, string tablename` | ds에 임시테이블 생성 작업 |
| `GetINFOWAGE_3260` | `ref DataSet ds` | 수당,공제,근태설정 |
| `GetMSTWGBCDatas` | `string[] data, string date, string gubn, ref DataSet ds` | 해당사번정보 |
| `GetWGBC_SDDatas` | `DataSet ds` | - |
| `GetWGBC_LISTDatas` | `string yymm, string sqno, string[] data, string gubn, string tsdt, DataSet ds` | 변동항목처리 |
| `GetMSTWGBCDatas` | `string yymm, string sqno, string sabn, DataSet ds` | - |
| `GetINFOWAGE_3290` | `ref DataSet ds` | 수당,공제설정 |
| `GetTRSSGSP_LISTDatas` | `string[] data, string date, string jgdy, string gubn, ref DataSet ds` | 별도지급항목 조회 |
| `GetTRSSGSP_32D0Datas` | `string[] data, string date, ref DataSet ds` | 별도지급항목내역서조회 |
| `GetTRSSGSPDatas` | `string yy, string jday, string sabn, ref DataSet ds` | 별도지급항목관리 저장테이블 |
| `GetMSTPBSDDatas` | `string yy, ref DataSet ds` | - |
| `GetSLIP_SCHEMA` | `ref DataSet ds` | - |
| `GetCRST_SCHEMA` | `ref DataSet ds` | - |
| `GetDRST_SCHEMA` | `ref DataSet ds` | - |
| `GetSEARCH_CNCDatas` | `DataSet ds, string site, string filter, string gubn, string lday` | 부서, 계정과목 조회 |
| `GetSEARCH_CNC1Datas` | `DataSet ds, string site, string gubn, string code, string lday` | 관리항목1 |
| `GetCNC1_DTDatas` | `DataSet ds, string site, string gubn, string cnc1` | - |
| `GetCNC2_DTDatas` | `DataSet ds, string site, string cnc1, string gubn, string cnc2` | - |
| `GetCNC3_DTDatas` | `DataSet ds, string site, string cnc2, string gubn, string cnc3` | - |
| `GetSEARCH_CNC2Datas` | `DataSet ds, string site, string gubn, string cnc1` | 관리항목2 |
| `GetSEARCH_CNC3Datas` | `DataSet ds, string site, string gubn, string cnc2, string lday` | 관리항목3 |
| `GetMSTCRSTDatas` | `ref DataSet ds` | 대변계정과목설정 |
| `Getcol_ListDatas` | `string tableName, ref DataSet ds` | 컬럼리스트 |
| `GetMSTACNTDatas` | `ref DataSet ds` | 계정코드 |
| `Get32J2_DRSTDatas` | `ref DataSet ds, string[] data` | 차변계정과목설정 |
| `GetMSTDRSTDatas` | `ref DataSet ds` | 차변계정과목설정테이블 |
| `Get2100_MSTCNTRDatas` | `string cncd, DataSet ds` | 관리항목 유형 조회 |
| `GetCNC1_Datas` | `DataSet ds, string site, string gubn, string cnc1` | - |
| `GetTRSSLIPDatas` | `ref DataSet ds, string yymm, string gubn, string sq` | 전표처리내역 테이블 |
| `GetTRSSLIP_delDatas` | `ref DataSet ds, string yymm, string gubn, string sq` | 전표처리내역 테이블 |
| `GetMSTCNTRDatas` | `ref DataSet ds, string code` | - |
| `Get2100_SLIP_STORYDatas` | `DataSet ds` | 전표이력 구조 |
| `Get2100_SLIPAPPR_STORYDatas` | `DataSet ds` | 전표이력 구조 |
| `GetTRSATSLDatas` | `ref DataSet ds` | 회계전표테이블 |
| `GetTRSAPPRDatas` | `ref DataSet ds` | 미승인전표테이블 |
| `GetTRSDECIDatas` | `ref DataSet ds` | 미승인전표결의서테이블 |
| `GetSUMATSLDatas` | `ref DataSet ds, string yy` | 회계월누계테이블 |
| `GetSUMATCNDatas` | `ref DataSet ds, string yy` | 관리항목별 회계월누계테이블 |
| `GetMSTSDTXDatas` | `ref DataSet ds, string yy` | 간이세액표 조견표 테이블 2025년으로 업데이트 |
| `GetTRSWORKDatas` | `ref DataSet ds, string yy, string sabn` | * 신가병원 발령사항 테이블 조회 |
| `GetTrsInsrDatas` | `string sabn, ref DataSet ds` | 건강보험 (보수월액) // HCM |
| `GetTrsInsr2Datas` | `string sabn, ref DataSet ds` | 국민연금 (기준소득월액) // HCM |
| `GetMSTEMBSlist` | `ref DataSet ds, string glov, string depr, string name, bool udchek` | 사원조회 |
| `GetMSTWGBSDatas` | `string sabn, ref DataSet ds` | 급상여기본정보 |
| `GetMSTEMBSDatas` | `string sabn, ref DataSet ds` | 해당사번정보 |
| `GetTRSWGPYDatas_3250` | `ref DataSet ds, string yymm, string sqno, string sabn` | 급여처리정보 |
| `GetTRSWGBNDatas_3250` | `ref DataSet ds, string yymm, string sqno, string sabn` | 상여처리정보 |
| `GetINFONTAXDatas` | `ref DataSet ds` | 비과세설정 |
| `GetMSTTTBLDatas` | `string yymm, ref DataSet ds` | 비과세설정 |
| `GetTMPWGPYDatas` | `string jogun1, string jogun2, string sabn, string gubn, ref DataSet ds` | 급여처리내역 임시테이블생성 |
| `GetTMPSGPYDatas` | `string jogun1, string jogun2, string sabn, string gubn, ref DataSet ds` | 급여소급처리내역 |
| `GetTMPWGBNDatas` | `string jogun1, string jogun2, string sabn, string gubn, ref DataSet ds` | 상여처리내역 |
| `GetTMPSGBNDatas` | `string jogun1, string jogun2, string sabn, string gubn, ref DataSet ds` | 상여소급처리내역 |
| `GetINFOWAGE_32E0` | `ref DataSet ds` | 수당,공제,근태설정 |
| `GetTRSWGPYDatas` | `string[] data, string date, string gubn, string yymm, int num, ref DataSet ds` | 해당사번정보 |
| `GetTRSWGPYDatas` | `string yymm, int sqno, ref DataSet ds` | 급여내역 저장테이블 |
| `GetTMPWGP1Datas` | `string yymm, int sqno, string sabn, ref DataSet ds` | 급여항목관리 이전급여누적 |
| `GetTRSSGPYDatas` | `string yymm, int sqno, string sabn, ref DataSet ds` | 급여소급관리 이전급여누적 |
| `GetTRSWGBNDatas` | `string yymm, int sqno, string sabn, ref DataSet ds` | 상여항목관리 이전급여누적 |
| `GetTRSSGBNDatas` | `string yymm, int sqno, string sabn, ref DataSet ds` | 상여소급항목관리 이전급여누적 |
| `GetMSTPBSDDatas_3250` | `ref DataSet ds` | MSTPBSD 조회 |
| `GetINFOWAGE_32F0` | `ref DataSet ds` | 수당,공제,근태설정 |
| `GetTRSWGBNDatas` | `string[] data, string date, string gubn, string yymm, int num, ref DataSet ds` | 해당사번정보 |
| `GetTRSWGBNDatas` | `string yymm, int sqno, ref DataSet ds` | 급상여고정항목 저장테이블 |
| `GetTable_32m0` | `ref DataSet ds, string yymm, string table, string sq1, string sq2` | - |
| `GetTRSGPAYData` | `ref DataSet ds, string yymm, int gubn1, int sqno1, int gubn2, int sqno2` | - |
| `GetMSTEMBSData` | `ref DataSet ds` | - |
| `GetVW_PAMASTER1Data` | `ref DataSet ds` | - |
| `GetVW_PAMASTER1_EMBSData` | `ref DataSet ds` | - |
| `GetVW_PAMASTER1_WGBSData` | `ref DataSet ds` | - |
| `GetMSTWGBSData` | `ref DataSet ds` | - |
| `GetINFOWAGE_32S0` | `ref DataSet ds` | 수당,공제,근태설정 |
| `GetTRSINSUDatas` | `string[] data, string date, string gubn, ref DataSet ds` | 해당사번정보 |
| `GetINSU_GJDatas` | `DataSet ds` | - |
| `GetINSU_LISTDatas` | `string yymm, string sqno, string[] data, string gubn, string tsdt, DataSet ds` | 변동항목처리 |
| `GetTRSINSUDatas` | `string yymm, string sqno, string sabn, DataSet ds` | - |
| `GetMSTWKGBDatas` | `string yy, ref DataSet ds` | - |

## 📂 WAGE3400 모듈

| 메소드명 | 파라미터 | 역할 / 설명 |
| :--- | :--- | :--- |
| `GetINFOBASEDatas` | `ref DataSet ds` | 기본설정(INFOBASE) |
| `GetINFOWAGEDatas` | `ref DataSet ds` | 수당,공제,근태설정(INFOWAGE) |
| `GetINFODEFLDatas` | `ref DataSet ds` | 기타설정(INFODEFL) |
| `GetSYSLINESDatas` | `ref DataSet ds` | 회사기본정보 |
| `GetINFOCALCDatas` | `ref DataSet ds` | 일할계산식(INFOCALC) |
| `GetINFWOAGE_ADatas` | `ref DataSet ds` | 처리수당(INFOWAGE) |
| `GetMSTEMBSDatas` | `ref DataSet ds, string[] data, string tsdt` | 인사기본정보 |
| `GetTRSSGPYDatas` | `ref DataSet ds, string[] data, string yymm, string sq` | 급여소급처리내역 |
| `GetTRSSGPY2Datas` | `ref DataSet ds, string[] data, string frym, string toym` | 급여소급처리내역 |
| `GetTMPSGPYDatas` | `ref DataSet ds, string[] data, string yymm, string sq` | 급여소급처리내역(작업년월순번이전지급내역) |
| `GetTRSWGPYDatas` | `ref DataSet ds, string[] data, string yymm, string sq` | 급여처리내역 |
| `GetTRSWGPY2Datas` | `ref DataSet ds, string[] data, string frym, string toym` | 급여처리내역 |
| `GetTRSWGBNDatas` | `ref DataSet ds, string[] data, string yymm, string sq` | 상여처리내역 |
| `GetTRSSGBNDatas` | `ref DataSet ds, string[] data, string yymm, string sq` | 상여소급처리내역 |
| `GetTMPWGPYDatas` | `ref DataSet ds, string[] data, string yymm, string sq` | 급여처리내역(작업년월순번이전지급내역) |
| `GetTMPWGBNDatas` | `ref DataSet ds, string[] data, string yymm, string sq` | 상여처리내역(작업년월순번이전지급내역) |
| `GetTMPWGBNDatas` | `ref DataSet ds, string[] data, string frym, string toym, string sq` | 상여처리내역(작업년월순번이전지급내역) |
| `GetTMPSGBNDatas` | `ref DataSet ds, string[] data, string yymm, string sq` | 상여소급처리내역(작업년월순번이전지급내역) |
| `GetTMPSGBNDatas` | `ref DataSet ds, string[] data, string frym, string toym, string sq` | 상여소급처리내역(작업년월순번이전지급내역)(상여) |
| `GetMSTGTMMDatas` | `ref DataSet ds, string[] data, string yymm` | 월근태관리(급여) |
| `GetMSTGTMMDatas` | `ref DataSet ds, string[] data, string frym, string toym` | 월근태관리(상여) |
| `GetMSTGTDDDatas` | `ref DataSet ds, string[] data, string frdate, string todate` | 일근태관리(상여) |
| `GetINFOJOWGDatas` | `ref DataSet ds` | 직종별수당,공제설정 |
| `GetINFONTAXDatas` | `ref DataSet ds` | 비과세설정 |
| `GetINFOGUNSDatas` | `ref DataSet ds` | 근속수당설정 |
| `GetMSTWGFXDatas` | `ref DataSet ds, string[] data` | 급상여고정항목정보 |
| `GetMSTWGPCDatas` | `ref DataSet ds, string[] data, string yymm, string sq` | 급여변동항목정보 |
| `GetMSTWGBCDatas` | `ref DataSet ds, string[] data, string yymm, string sq` | 상여변동항목정보 |
| `GetMSTWGTXDatas` | `ref DataSet ds, string[] data` | 급상여고정세액정보 |
| `GetMSTHOBODatas` | `ref DataSet ds` | 호봉테이블 |
| `GetMSTLICEDatas` | `ref DataSet ds` | 자격코드 |
| `GetMSTTTBLDatas` | `ref DataSet ds, string year` | 소득세기본세율표 |
| `GetTRSPLICDatas` | `ref DataSet ds, string[] data` | 개인별자격면허정보 |
| `GetTRSPLOADatas` | `ref DataSet ds, string[] data` | 개인별대출사항정보 |
| `GetTRSPSAVDatas` | `ref DataSet ds, string[] data` | 개인별저축사항정보 |
| `GetMSTPBSDDatas` | `ref DataSet ds, string yymm` | 급상여지급내역 |
| `GetTRSDCSHDatas` | `ref DataSet ds` | 대출금상환내역정보 |
| `GetMSTWGBSDatas` | `ref DataSet ds, string[] data` | 급상여정보 |
| `GetMSTEMBSlist` | `ref DataSet ds, string glov, string depr, string name, bool udchek` | 사원조회 |
| `GetMSTWGBSDatas` | `string sabn, ref DataSet ds` | 급상여기본정보 |
| `GetMSTEMBSDatas` | `string sabn, ref DataSet ds` | 해당사번정보 |
| `GetTRSSGPYDatas_3420` | `ref DataSet ds, string yymm, string sqno, string sabn` | 급여소급처리정보 |
| `GetTRSSGBNDatas_3420` | `ref DataSet ds, string yymm, string sqno, string sabn` | 상여소급처리정보 |
| `GetMSTWGTXDatas` | `ref DataSet ds, string sabn` | 급상여고정세액정보 |
| `GetMSTTTBLDatas` | `string yymm, ref DataSet ds` | 비과세설정 |
| `GetTMPWGPYDatas` | `string jogun1, string jogun2, string sabn, string gubn, ref DataSet ds` | 급여처리내역 임시테이블생성 |
| `GetTMPSGPYDatas` | `string jogun1, string jogun2, string sabn, string gubn, ref DataSet ds` | 급여소급처리내역 |
| `GetTMPWGBNDatas` | `string jogun1, string jogun2, string sabn, string gubn, ref DataSet ds` | 상여처리내역 |
| `GetTMPSGBNDatas` | `string jogun1, string jogun2, string sabn, string gubn, ref DataSet ds` | 상여소급처리내역 |
| `GetTRSWGPYDatas` | `string yymm, string sq, string sabn, ref DataSet ds` | 급여처리내역 |
| `GetTRSWGBNDatas` | `string yymm, string sq, string sabn, ref DataSet ds` | 상여처리내역 |
| `GetINFOWAGE_32E0` | `ref DataSet ds` | 수당,공제,근태설정 |
| `GetTRSSGPYDatas` | `string[] data, string date, string gubn, string yymm, int num, ref DataSet ds` | 해당사번정보 |
| `GetTRSSGPYDatas` | `string yymm, int sqno, ref DataSet ds` | 급상여고정항목 저장테이블 |
| `GetTRSWGPYDatas` | `string yymm, int sqno, ref DataSet ds` | 급상여고정항목 저장테이블 |
| `GetTMPWGP1Datas` | `string yymm, int sqno, string sabn, ref DataSet ds` | 급여항목관리 이전급여누적 |
| `GetTRSSGPYDatas` | `string yymm, int sqno, string sabn, ref DataSet ds` | 급여소급관리 이전급여누적 |
| `GetTRSWGBNDatas` | `string yymm, int sqno, string sabn, ref DataSet ds` | 상여항목관리 이전급여누적 |
| `GetTRSSGBNDatas` | `string yymm, int sqno, string sabn, ref DataSet ds` | 상여소급항목관리 이전급여누적 |
| `GetINFOWAGE_32F0` | `ref DataSet ds` | 수당,공제,근태설정 |
| `GetTRSSGBNDatas` | `string[] data, string date, string gubn, string yymm, int num, ref DataSet ds` | 해당사번정보 |
| `GetTRSSGBNDatas` | `string yymm, int sqno, ref DataSet ds` | 상여소급 저장테이블 |
| `GetWAGE33Q0_SearchDatas` | `ref DataSet ds, string[] data, string[] join_qry` | 급상여대장 |

## 📂 WAGE3A00 모듈

| 메소드명 | 파라미터 | 역할 / 설명 |
| :--- | :--- | :--- |
| `GetINFOBASEDatas` | `ref DataSet ds` | 기본설정(INFOBASE) |
| `GetSYSLINESDatas` | `ref DataSet ds` | 회사기본정보 |
| `GetMSTEMBS_3A10` | `ref DataSet ds, string yy, int gubn, int ipgu, string[] data` | 인사기본정보 대상연도 작업구분 입사일적용기준 처리범위 |
| `GetTRSDYYCData` | `ref DataSet ds, string yy, string[] data` | 연차정보 대상연도 처리범위 |
| `GetINFODYATData` | `ref DataSet ds, string[] data` | 연차환경설정 |
| `GetDyycQtyData` | `ref DataSet ds, string yymm` | - |
| `GetINFOWAGE_3A10Data` | `ref DataSet ds` | 수당공제근태설정 |
| `GetMSTGTMMData` | `ref DataSet ds, string yyfr, string yyto, string[] data` | - |
| `GetTRSDYYC_DEL` | `ref DataSet ds, string yy, int gubn, int ipgu, string[] data` | 인사기본정보 대상연도 작업구분 입사일적용기준 처리범위 |
| `GetTRSDYYC_LIST` | `ref DataSet ds, string yy` | 연차작업사원리스트 대상연도</param |
| `GetTRSDYYC_3a20` | `ref DataSet ds, string yy, string sabn` | - |
| `GetINFODYAT_3a20` | `ref DataSet ds, string code` | - |
| `GetMSTGTMM_3a20` | `ref DataSet ds, string sabn, string lcfrdt, string lctodt, string bdjb, int wkyy` | - |
| `GetMSTEMBS_3A20` | `ref DataSet ds, string sabn` | - |
| `GetMSTEMBS_3A30` | `ref DataSet ds, string yy, int gsgu, string[] data` | 인사기본정보 대상연도 작업구분 입사일적용기준 처리범위 |
| `GetTRSDYYC_3A30DEL` | `ref DataSet ds, string yy, int gsgu, string[] data` | 인사기본정보 대상연도 작업구분 입사일적용기준 처리범위 |
| `GetTRSGHGTData` | `ref DataSet ds, string yy, string sabnfr, string sabnto` | 근태사용내역 |
| `GetMSTEMBS_3A40` | `ref DataSet ds, string yy, int gsgu, string[] data, int gubn` | 인사기본정보 대상연도 작업구분 입사일적용기준 처리범위 |
| `GetTRSDYYC_3A40` | `ref DataSet ds, string yy, string[] data, int gubn` | 연차정보 대상연도 처리범위 |
| `GetSEARCH_3A60` | `ref DataSet ds, string yy, string[] data, string orgu, string sogn` | - |
| `GetTRSGHGTSEARCH` | `ref DataSet ds` | 근태사용내역조회 |
| `GetSEARCH_3A70` | `ref DataSet ds, string[] data` | 조회 - 사원세부정보 |
| `GetSEARCH_3A70_Detail` | `ref DataSet ds, string[] data` | 조회 - 그리드 내용 |
| `GetSEARCH_3A70_Detail_2` | `ref DataSet ds, string[] data` | 조회 - 사원월차정보 |
| `GetSEARCH_3A80` | `ref DataSet ds, string[] data` | search용 임시테이블 생성 |
| `GetGHGTSEARCH_3A80` | `ref DataSet ds, string[] data` | 근태사용등록내역 |
| `GetDYYCSEARCH_3A80` | `ref DataSet ds, string[] data` | 연차내용 |

