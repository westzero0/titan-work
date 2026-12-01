# 타이탄 관리자 화면 vs 업계 ERP·현장관리 제품 비교 (2026-12-01)

> **출처 확인 상태: 2026-12-01 공식 사이트로 확인함(일부 항목은 미확인).** 처음 작성할 때는 웹 접근이 막혀 기억으로 채웠고, 이후 각 제품 공식 페이지를 열어 다시 확인했습니다. 표의 "확인" 칸에 확인 여부와 실제로 연 페이지를 적었습니다. 요금제별 제공 여부는 확인하지 않았습니다.
> **고친 내용(기억과 달랐던 것):** ① Buildertrend '청구·입금' → 공식 페이지는 청구서 기능 설명 없이 '온라인 결제'만 소개. ② Jobber '배차·일정 보드' → '배차'라는 기능명은 없고 일정·캘린더와 지도 경로 배정(Map and Routing)·GPS 추적으로 소개. ③ Fieldwire '점검표 양식' → 홈페이지는 '점검(inspections)·디지털 양식'으로 소개(체크리스트라는 이름은 홈페이지에 없음). ④ Procore '예산 대비 실적(Budget vs Actual)' → '실시간 예산 추적'으로 소개되고 해당 이름은 못 봄. ⑤ 시프티 '출퇴근(위치)' → 위치·와이파이·QR 인증, '근태 이상 알림' → 출퇴근 기록 누락·초과근무 안내 알림. ⑥ 더존 '거래처 원장'은 열어 본 더존 페이지에서 언급을 찾지 못해 미확인으로 남김.

## 1. 지금 타이탄 관리자에 있는 기능

### PC 통합 관리 (`hub.html` 왼쪽 메뉴)
| 그룹 | 메뉴 | 파일 | 하는 일 |
|---|---|---|---|
| 핵심 업무 | 대시보드 | `hub.html` | 오늘 처리할 일 칩(미확인 공수·미입금 현장·임박 납기), KPI 4개(활성 현장·이번 달 공수·견적 누계·미수금), 활성 현장 카드(견적발송→계산서→입금 3단계, 납기 D-day), 최근 견적 5건, Ctrl+K 전역 검색 |
| 핵심 업무 | 공수확인 | `desktop.html` | 날짜×직원 공수 표, 일보에서 올라온 공수 확인·수정, 일보 삭제, 엑셀 |
| 핵심 업무 | 인건비 계산 | `payroll.html` | 월별 직원별 근무일수·공수·금액(공수×일당), 급여정산 엑셀 생성 |
| 현장·인력 | 일정 | `schedule.html` | 월 달력, 현장 일정(주/야/조, 인원·차량·공정·전달사항), 여러 날 등록, 휴무자·전체 휴무 |
| 현장·인력 | 인원 | `staff.html` | 직원 등록·비밀번호·재직/퇴사·직원앱 표시, 차량 관리 |
| 현장·인력 | 안전점검 보고서 | `safety-report.html` | 점포별 안전점검 진행 현황, 구간별 진행, 사진, 인쇄 |
| 영업·정산 | 거래처·현장 | `trade.html` | 거래처·현장 등록/수정, 납기, 진행/완료, 진행 단계, 미등록 현장 정리 |
| 영업·정산 | 견적서 | `quote.html` | 견적서 작성·목록·상태(작성중/발행/취소) |
| 영업·정산 | 수금 관리 | `receivable.html` | 청구 등록, 세금계산서일, 건별 입금, 경과일, 월별 필터 |
| 자산·관리 | 자재 단가 | `price.html` | 단가 0원 자재에 단가 입력 |
| 자산·관리 | 보고서·통계 | — | (이번 작업 전까지 '준비 중') |

### 모바일 관리자 (`admin.html`)
일정 달력(작업/휴무), 일정 등록·수정, 미등록 현장 확인, 인원 등록·관리, 거래처·현장 등록, 자재 마스터 등록, 직원앱 표시 설정, 입금 기록, 오늘 작업 요약 대시보드, 급여정산 다운로드.

### 직원앱 (`index.html` + `script.js`)
작업일보 제출(현장·공수·사용 자재·사진), 현장 일정 보기, 진행 중 현장, 안전점검 수첩(`safety.html`).

## 2. 레퍼런스 (공식 사이트 확인 2026-12-01)

| # | 제품 | 종류 | 공식 주소 | 관리자 화면에서 참고할 기능·패턴 | 확인 (실제로 연 페이지) |
|---|---|---|---|---|---|
| 1 | Procore | 건설 프로젝트 관리 (해외) | https://www.procore.com | 일일 보고(Daily Log, GPS 기록 언급), 실시간 예산 추적, 변경 지시(Change Order), 하자·펀치리스트(도면 위에 항목 배치), 사진·영상(Photos & Videos), 문서·도면 개정 관리 | 확인(2026-12-01) — https://www.procore.com/project-management , https://www.procore.com/project-management/punch-list , https://www.procore.com/quality-safety . 단 'Budget vs Actual'이라는 이름은 못 봄 |
| 2 | Buildertrend | 시공사용 공사 관리 (해외) | https://buildertrend.com | 현장별 원가(Job Costing)와 예상 대비 실제 비용 비교, 간트 차트·의존 관계 일정, 일일 작업 기록(사진·출석·지연·자재), 고객 포털, 변경 지시, 온라인 결제 | 확인(2026-12-01) — https://buildertrend.com/financial-tools/construction-budgeting-software/ , https://buildertrend.com/project-management/schedule/ , https://buildertrend.com/project-management/daily-logs/ . 고객 포털·변경 지시·결제는 홈페이지 메뉴명으로만 확인(해당 하위 페이지는 안 열어 봄). 청구서 기능 설명은 못 찾음 |
| 3 | Raken | 현장 일일 보고·출역 (해외) | https://www.rakenapp.com | 일일 보고서(타임카드·사진·인원 포함), 타임카드·모바일 출퇴근, 생산량 추적, 안전교육(Toolbox Talk) 서명·기록 | 확인(2026-12-01) — https://www.rakenapp.com/features/daily-reports , https://www.rakenapp.com/features/production-tracking , https://www.rakenapp.com/features/toolbox-talks |
| 4 | Fieldwire | 현장 작업·점검 관리 (해외) | https://www.fieldwire.com | 도면 위 작업 핀, 점검(inspections)·디지털 양식, 펀치리스트, 예약 PDF 보고서 | 확인(2026-12-01) — https://www.fieldwire.com/ , https://www.fieldwire.com/blog/field-task-management/ (핀). '점검표(체크리스트)'라는 이름은 홈페이지에서 못 봄 |
| 5 | Jobber | 필드서비스 관리 (해외) | https://getjobber.com | 견적·일정·청구서 기능, 캘린더·지도 경로 배정(Map and Routing)·GPS 추적, 청구서 자동 독촉(Automated Invoice Follow-ups), 고객 포털(Client Portal) | 확인(2026-12-01) — https://getjobber.com/features/ . '배차 보드'라는 이름과 견적→작업→청구가 한 줄로 이어지는 흐름 설명은 못 찾음 |
| 6 | ServiceTitan | 전기·설비 업체용 필드서비스 (해외) | https://www.servicetitan.com | 배차 화면(드래그로 기사 배정), 기사 도착 추적·알림, 매출 추이 대시보드·기사별 성과 스코어카드 | 확인(2026-12-01) — https://www.servicetitan.com/features/dispatch-software , https://www.servicetitan.com/features/field-reporting-software . 전기·HVAC·배관 업종 페이지는 홈페이지 메뉴로 확인 |
| 7 | 시프티 (Shiftee) | 근태·근무일정 관리 (국내) | https://www.shiftee.io/ko | 위치·와이파이·QR 출퇴근 기록, 근무일정, 휴가 관리, 출퇴근 기록 누락 알림 | 확인(2026-12-01) — http://shiftee.io/ko (shiftee.io는 이 주소로 이동함) |
| 8 | 더존 (Douzone) ERP | 회계·인사 ERP (국내) | https://www.douzone.com | 전자세금계산서(WEHAGO, 더존 ERP 연동), 재무·회계(Smart A 10), 인사·급여·근태 | 확인(2026-12-01) — https://www.douzone.com/product/etax.jsp , https://www.douzone.com/product/finance.jsp , https://www.douzone.com/product/management.jsp . '거래처 원장'은 열어 본 페이지에 언급이 없어 **미확인**(근거 못 찾음) |

> 참고: 확인 과정에서 도구가 페이지 내용을 요약해 준 것이라 문구는 원문 그대로가 아닙니다. 요금제별 제공 여부는 확인하지 않았습니다.

> 국내 "전문건설 하도급 현장관리" 전용 제품은 이번에도 찾아 확인하지 않아(미확인) 넣지 않았습니다. 2~3개 보강을 권합니다(검색어 예: "전문건설 현장관리 앱 출역 공수", "건설 일용직 노무비 관리 프로그램").

## 3. 빠진 기능·쓸 만한 화면 패턴 비교

"화면만" = 기존 서버 동작으로 가능, "서버" = Code.gs 변경 필요.

| 기능 / 화면 패턴 | 참고 레퍼런스 | 타이탄 현황(작업 전) | 구분 | 이번 처리 |
|---|---|---|---|---|
| 미수금 경과 구간표(30/60/90일) | Jobber, 더존 | 일부(경과일 배지만) | 화면만 | ✅ 구현 (`receivable.html`) |
| 목록 CSV/엑셀 내보내기 | 대부분 | 일부(급여·공수만) | 화면만 | ✅ 수금 목록 CSV |
| 현장별·직원별 투입 집계(통계) | Raken, ServiceTitan | 없음('준비 중') | 화면만 | ✅ 구현 (`stats.html`) |
| 월별 추이(공수·인건비) | Procore, ServiceTitan | 없음 | 화면만 | ✅ 최근 6개월 추이 |
| 현장 손익(매출 vs 인건비) | Buildertrend, Procore | 없음 | 화면만(간이) | ✅ 구현 (`report.html`, 인건비만) |
| 오늘 인력 배치 현황판 | ServiceTitan, Jobber | 없음(달력만) | 화면만 | ✅ 대시보드에 추가 |
| 중복 배정 경고 | ServiceTitan, 시프티 | 없음 | 화면만 | ✅ 일정 화면 |
| 현장 손익에 자재비 포함 | Buildertrend | 없음 | 서버 | ☐ 서버 변경 목록 참고 |
| 예산(실행예산) 대비 실적 | Procore, Buildertrend | 없음 | 서버 | ☐ |
| 작업일보 승인 흐름(제출→확인→반려) | Raken, Procore | 일부(공수 확인만) | 서버 | ☐ |
| 변경 지시·추가 공사 기록 | Procore, Buildertrend | 없음 | 서버 | ☐ |
| 현장 사진 대장(현장별 모아 보기) | Procore, Fieldwire | 일부(일보·안전점검에 흩어짐) | 서버 | ☐ |
| 출퇴근 위치 기록 | 시프티, Raken | 없음 | 서버 | ☐ |
| 자격증·안전교육 만료 알림 | Raken | 없음 | 서버 | ☐ |
| 미수 독촉 알림(문자·카톡) | Jobber | 없음 | 서버 + 외부 연동 | ☐ |
| 견적→청구 자동 연결 | Jobber | 일부(견적ID 수동 입력) | 서버 | ☐ |
| 발주처(거래처) 열람 포털 | Buildertrend, Jobber | 없음 | 서버 + 권한 | ☐ |
| 관리자 로그인·권한 구분 | 전부 | 없음(`getAuthToken` 자리만) | 서버 | ☐ |
| 변경 이력(누가 언제 고쳤나) | Procore | 없음 | 서버 | ☐ |
| 하자·펀치리스트 | Procore, Fieldwire | 없음 | 서버 | ☐ |
| 간트(기간 막대) 일정 보기 | Buildertrend | 없음(월 달력) | 화면만 | ☐ 다음 후보 |
| 직원별 월 근무 달력(출역표) | 시프티, Raken | 일부(공수확인 표) | 화면만 | ☐ 다음 후보 |
| 거래처 원장(청구·입금 누계) | 더존 | 일부(수금 화면 그룹) | 화면만 | ☐ 다음 후보 |
