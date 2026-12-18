# ARQOS UI 톤앤매너 (11.27, Figma [ARQOS] Product Design 기준)

> 2026.12.18 `ARQOS/맥락.md` 5장에서 옮김. Figma 화면 작업 전에 읽는다.

> 출처: HST-001, ADM-013, ADM-021, ADM-001-02, 스케줄 상세 패널, CMN-DLG, CMN-TST 화면과 그 화면에 쓰인 텍스트 스타일 · 변수 · 컴포넌트

- **인상**: 어두운 바탕에 정보가 촘촘한 관제 · 업무용 UI. 장식 거의 없음, 그림자는 모달에만. 강조색은 브랜드 파랑 하나, 나머지 색은 상태 표시에만
- **색 (변수)**
  - 화면 바탕 neutral/950 `#131318`, 모달 · 패널 바탕 neutral/850 `#232326`, 카드(그룹) surface/group 계열(비활성 `#2a2a2e`)
  - 구분선 border/layout/divider(`#2f2f34`), 그룹 테두리 border/group/default
  - 글자 text/primary(흰색) · secondary(회색) · tertiary(`#919197`) · disabled
  - 토글 · Primary 버튼 `#0b6fd4`, 선택 상태 brand/700 `#365b95`
  - 칩: 역할 · 계정 상태 · 진단 결과별 전용 색 (채도 낮은 바탕 + 밝은 글자)
- **글자 (Pretendard)**: display/medium 20 SemiBold(페이지 제목) · heading/large 16 SemiBold(모달 · 패널 제목) · label/medium, body/medium 14 Medium(주요 항목) · label/small 13 Medium(표 셀 · 보조 · 설명, 가장 많이 씀) · button/medium 14 SemiBold
- **간격 · 모서리**: 간격 2 / 4 / 8 / 12 / 16 / 20, 모서리 sm 4(입력 · 버튼 · 작은 박스) · md 8(카드) · lg 16(모달) · full(칩 · 토글)
- **패턴**
  - 모달: 폭 380, 제목 + 닫기 → 구분선 → 본문(좌우 16) → 구분선 → 왼쪽 취소(Ghost) · 오른쪽 저장(Primary)
  - 사이드 패널: 모달과 같은 머리 · 꼬리
  - 설정 목록(ADM-021, 11.27 재실측): **테두리 카드**(바탕 따로 없음, 테두리 `#414146` 1px, radius 8, padding 20, 간격 20) 안에 카드 제목(SemiBold) → 소분류(Medium 14 흰색) → 하위 목록. 하위 목록은 **왼쪽 1px 세로선(`#414146`) + 들여쓰기 8**, 항목 간격 12. 행은 이름 왼쪽 · 토글 오른쪽
  - 다이얼로그: 폭 360, 가운데 정렬 문구, 같은 폭 버튼 두 개(위험 동작은 붉은색)
  - 토스트: 파란 알약 + 정보 아이콘 + 닫기
  - 필터 선택(HST-001 진단 결과 등): ButtonToggle / Segment 칩
- **자주 쓰는 컴포넌트**: ButtonIconOnly, Toggle, TabBar, Segment / ButtonToggle, Chip(역할 · 계정 상태), Button(Primary · Ghost), SelectField, TextField, SearchField, DropdownFilter
- **설정 화면 원칙 (11.27 재분석, '밤티' 피드백 이후)**
  1. 컨트롤은 토글 하나만 쓴다. 체크박스 · 칩 · 꺾쇠 · 요약 문구를 섞지 않는다
  2. 위계는 굵기 · 크기로 표현한다. 회색 글자는 설명 문구에만 쓴다(구역 제목을 회색 라벨로 만들지 않는다)
  3. 구역은 테두리 카드로 나눈다. 바탕색 카드 · 가로 구분선으로 나누지 않는다
  4. 하위 관계는 세로선 + 들여쓰기로 표현한다
  5. 간격은 12(항목 사이) / 16~20(구역 사이) 두 단계만 쓴다
  6. 아코디언으로 접지 않고 모두 보여 준다. 길어지면 스크롤
  7. 색은 상태 표시에만 쓴다
- **테두리는 항상 레이아웃에서 제외 (중요, 11.27)**: 오토레이아웃 프레임의 Strokes 설정은 항상 **Excluded**(`strokesIncludedInLayout = false`)로 둔다. 새로 만들거나 고치는 프레임 모두 해당. DS 컴포넌트 인스턴스 안쪽은 원본 값을 따르므로 덮어쓰지 않는다
- **작업 시 주의**: Claude의 Figma 환경에는 Pretendard가 없다. 기존 화면의 글꼴 · 스타일은 바꾸지 말고 구조만 바꾼다. 시안 이미지는 Pretendard로 HTML을 렌더링해서 보여 준다
