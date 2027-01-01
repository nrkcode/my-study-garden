# My Study Garden

매일의 작은 배움을 기록하고, 잔디와 레벨 시스템으로 성장 과정을 한눈에 확인할 수 있는 **단일 파일 기반 학습 기록 웹 애플리케이션**입니다.

---
<table>
  <tr>
    <td><img width="450" src="https://github.com/user-attachments/assets/9384e00b-2623-4570-bd87-3b2ca28229be" /></td>
    <td><img width="450" src="https://github.com/user-attachments/assets/86597e5e-94cd-4615-9f36-4350d31a79c3" /></td>
  </tr>
  <tr>
    <td><img width="450" src="https://github.com/user-attachments/assets/cc4a5ae9-5487-4839-9693-ff13631988d4" /></td>
    <td><img width="450" src="https://github.com/user-attachments/assets/74d5242f-7c24-4d88-844e-f9f72079af6c" /></td>
  </tr>

  <tr>
    <td><img width="450" src="https://github.com/user-attachments/assets/e7297346-32ac-4ebd-9423-cdc31e39f338" /></td>
    <td><img width="450" src="https://github.com/user-attachments/assets/98e1c0cd-5145-4ce7-a746-a94fa1cf2d37" /></td>
  </tr>
  <tr>
    <td><img width="450" src="https://github.com/user-attachments/assets/3c3aa33a-a550-4384-8d9b-daed4dd967bc" /></td>
    <td><img width="450" src="https://github.com/user-attachments/assets/d985e3ad-9170-4b6c-ba03-c486beb21862" /></td>
  </tr>
  <tr>
    <td><img width="450" src="https://github.com/user-attachments/assets/f33e0af0-3011-4a0a-b5ef-72162d5bea71" /></td>
  </tr>
</table>

## 주요 기능

### 1. 대시보드 (Dashboard)
* **정원 성장 레벨 시스템**: 완료 기록이 있는 날짜당 `+10 XP`가 적립되며, 총 5단계로 성장합니다.
  * Lv.1 씨앗 (0~40 XP)
  * Lv.2 새싹 (50~90 XP)
  * Lv.3 어린잎 (100~140 XP)
  * Lv.4 작은 나무 (150~190 XP)
  * Lv.5 성장하는 나무 (200+ XP)
* **핵심 학습 요약**: 누적 학습일, 누적 학습시간, 현재/최장 연속 학습일, 전체 완료 기록 수를 제공합니다.
* **학습 잔디 미리보기**: 최근 16주간의 학습 흐름을 한눈에 볼 수 있으며, 각 칸을 클릭해 캘린더로 이동할 수 있습니다.
* **분야별 누적 학습시간**: `sw 기초`, `프로그래밍`, `인공지능(AI)`, `기타` 분야별 학습 비중을 막대그래프로 보여줍니다.

### 2. 캘린더 (Calendar)
* **월별 학습 잔디 캘린더**: 일별 학습시간에 따라 5단계 녹색 농도로 표시됩니다.
* **선택 날짜 기록 확인**: 날짜를 클릭해 해당 일자의 할 일(To-Do)과 완료 기록을 바로 확인하고, **데일리 기록** 페이지로 이동할 수 있습니다.

### 3. 데일리 기록 (Daily Log)
* **날짜별 기록 관리**: 이전/다음 날짜 이동 및 날짜 선택기를 통해 과거 기록을 열람하거나 수동으로 추가·수정할 수 있습니다.
* **학습 타이머 (오늘 날짜 전용)**
  * **스톱워치**: 누적 학습시간 측정
  * **카운트다운**: 목표 시간(1~300분) 설정 후 측정
  * **뽀모도로**: 집중 25분 / 휴식 5분 모드 지원
  * 측정된 시간을 클릭 한 번으로 학습 기록 작성 폼에 자동 입력할 수 있습니다.
* **To-Do 및 상세 학습 기록**
  * 할 일(To-Do)을 먼저 등록하고, 완료 시 상세 학습 기록으로 전환할 수 있습니다.
  * **이해도 별점 평가**: 1~5점의 별점 UI(호버 미리보기 및 노란색 계열 강조 컬러 적용)로 직관적인 이해도 평가가 가능하며, 목록 카드와 상세 모달에도 별 아이콘으로 표시됩니다.
* **주간 학습 시간 차트**: 데일리 기록 페이지 하단에 위치하며, 현재 선택된 날짜가 포함된 주(월~일)의 학습시간을 막대그래프로 시각화하고 선택된 날짜를 강조합니다.

### 4. 통계 (Statistics)
* **월별 학습 통계**: 월간 총 학습시간, 공부기록일, 학습일 평균 시간, 진행 예정 To-Do 수, To-Do 완료율을 제공합니다.
* **월별 공부시간 · 기록일 추이 그래프**: 최초 기록일 기준 3개월 전부터 현재 월까지 가로 스크롤 가능한 통합 막대그래프를 제공하며, 막대를 클릭해 해당 월 통계로 전환할 수 있습니다.

### 5. 아카이브 (Archive)
* 전체 학습 기록과 To-Do를 날짜, 학습 분야, 상태(완료/예정)별로 필터링해 검색하고 관리할 수 있습니다.

### 6. 편의 기능 및 테마
* **라이트 / 다크 테마 전환**: 눈이 편안한 포레스트 그린 팔레트와 별점용 노란색 포인트 컬러가 두 테마 모두에 최적화되어 있습니다.
* **데이터 백업 및 복원**: `localStorage` 기반으로 동작하며, JSON 파일 내보내기(백업)와 불러오기(복원)를 지원합니다.

## 데이터 구조 (`localStorage` key: `my_study_garden`)

```json
{
  "id": "done_1735750000000_abcd",
  "status": "done",
  "date": "2027-01-02",
  "category": "프로그래밍",
  "topic": "비동기 처리와 Promise 이해",
  "time": 60,
  "learned": "배운 핵심 내용",
  "difficult": "어려웠던 점 또는 궁금한 점",
  "rating": 4,
  "goal": "내일의 학습 목표",
  "createdAt": 1735750000000
}
```

```
my-study-garden.html
├── <style>        그린 컬러 시스템(라이트/다크 CSS Variables), 별점(노란색 계열), 레이아웃·반응형·모달·차트 스타일
├── <header>       브랜드 로고(SVG), 테마 전환, JSON 백업/복원, 5개 탭 네비게이션
├── <main>
│   ├── #page-dashboard   레벨 히어로 + 인라인 로드맵 + 요약 지표 + 잔디 + 분야별 바
│   ├── #page-calendar    월별 잔디 캘린더 + 선택일 목록
│   ├── #page-daily       집중 타이머 + 통합 목록 (모달 호출 버튼) + 주간 학습 시간
│   ├── #page-stats       월별 통계 KPI + 월별 공부시간·기록일 통합 가로스크롤 그래프
│   └── #page-archive     전체 기록 필터링 및 관리
├── Modals         #todoModal, #studyModal(별점 UI), #detailModal(별점 표시)
└── <script>       SVG 아이콘 팩토리, 별점 렌더링, 테마 전환, localStorage CRUD, 통계/스트릭 계산, 타이머 제어
```

## Font & License
- 본 프로젝트는 Google Fonts의 **[Gowun Dodum](https://fonts.google.com/specimen/Gowun+Dodum)** 폰트를 사용합니다.
- 라이선스: [SIL Open Font License 1.1 (OFL-1.1)](https://scripts.sil.org/OFL)

