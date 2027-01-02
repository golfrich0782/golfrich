# 골프리치 홈페이지 배포 메모

- 작업 폴더: `work/golfrich/gh-pages-deploy/` (원격 `https://github.com/golfrich0782/golfrich.git`)
- **GitHub Pages 소스 브랜치는 `gh-pages`(legacy)이다.** `main`은 소스 보관용.
- 배포하려면 두 곳 모두 push:
  ```
  git push origin main
  git push origin main:gh-pages
  ```
- 라이브: https://golfrich0782.github.io/golfrich/ · 통합 앱 `/hub/`
- 2026-12-29 `9e780b6` 회원 추천 식당(수라상) 섹션 추가 — 회원 무료 추천, 제휴 할인 협의 중.
  - 검수 스크린샷: `work/golfrich/gh-pages-live-qa/local-*.png`
- 2026-12-29 `e1be8cf` 「안심 예약」(#safety) 섹션 추가 — 신뢰 장치 5가지, 히어로·패키지 영역 선언 한 줄. 라이브 `built e1be8cf` 확인.
  - 검수 스크린샷: `work/golfrich/gh-pages-qa-safety-2026-12-29/`
- 2026-12-30 `#local` 확장 — 사장님이 다녀온 시라차 가게 중 가격대가 확인된 23곳을 사진 없는 컴팩트 카드로 추가(전체 27장). 분류 칩 양식·일식·중식·뷔페 4종 추가(19종), 칩별 카드 수 표시. 시라차 40곳 중 17곳은 제외(자택·숙소·골프장·역, 가격 미표시). QA: `work/golfrich/gh-pages-qa-local-40-2026-12-30/`.
- 2026-12-30 `#local`에 쇼핑몰 2곳 추가 — Central Si Racha(쇼핑몰)·Robinson Sriracha(쇼핑몰·마트), 가격대 기준 예외(쇼핑몰), 영업시간 표시 추가, 전체 29장. QA: `work/golfrich/gh-pages-qa-local-40-2026-12-30/`.
- 2026-12-31 `#local`에 시라차 아침시장 무삥(หมูบิ้ง) 노점 카드 1장 추가 — 사진 카드(assets/mooping-skewers-2026-12-31.webp, 얼굴 없는 음식 사진), 분류 칩 `노점` 신설(시장·노점), 전체 30곳. QA: `work/golfrich/gh-pages-qa-local-menu-2026-12-31/`.
- 2026-12-31 `#organization`(조직도) 섹션 추가 — 공개용 조직도 `assets/org-chart-2027.png`(1080×1430, `2027-01-01 기준`), 시라차 골프 현장 사진 아래·안심 예약 위. 제목·리드·캡션 + 이미지 탭 시 원본 열기(`크게 보기 →`). QA: `work/golfrich/gh-pages-qa-org-2026-12-31/`.
- 2026-12-31 통합 앱(`hub/index.html`) 메인(`#panel-golfrich`)에 「계열 · 자회사」 섹션 추가 — 온워드데스크(`https://onwarddesk.netlify.app/`)·bdr. 사업개발연구소(`https://bdr-lab.netlify.app/`) 카드 2장, `공식 채널` 아래·메인 패널 마지막. 탭 바·`manifest.json`·메타 설명은 변경 없음. QA: `work/golfrich/hub-qa-bdr-2026-12-31/`.
- 2026-12-31 통합 앱(`hub/index.html`) 탭 줄에 `bdr.` 탭(3번째, Onward Desk 옆)과 `#panel-bdr` 패널 추가 — hero(`https://bdr-lab.netlify.app/`)·홈페이지 카드·이메일 문의(`a01093258988@gmail.com`)·연구소 안내. 탭 줄을 grid 4열 → flex 가로 스크롤 허용(넘칠 때만)으로 바꿔 5개 탭이 390·375·360px에서 모두 한 줄에 들어가게 조정, 서비스워커 캐시 `golfrich-hub-v3`. QA: `work/golfrich/hub-qa-bdr-tab-2026-12-31/`.
- 2026-12-31 bdr 표기 정리 — `자회사` → `운영: 온워드데스크`. 조직도 이미지 재생성(`assets/org-chart-2027.png`, 제목 「㈜골프리치 · 계열·연구소 조직도」, bdr 박스 「운영: 온워드데스크」), `#organization` 제목·리드·alt·캡션, 통합 앱 「계열 · 연구소」 섹션·bdr 카드 부제·bdr 탭 hero/note, 메타 설명. QA: `work/golfrich/gh-pages-qa-bdr-label-2026-12-31/`.
- 2026-12-31 `#organization` 조직도 이미지를 사진판으로 교체 — `assets/org-chart-2027.png`(1080×1520, 대표이사·유진 비서실장·라미란 과장·척도 대리 원형 프로필 사진 반영, 워터마크 제거), `<img>` height 1430→1520. 다른 섹션·허브 변경 없음. QA: `work/golfrich/gh-pages-qa-org-photos-2026-12-31/`.
- 2027-01-01 `#package` 견적표 금액 표시 — 3박 5일 `784,300원~` · 4박 6일 `1,020,050원~`(4인 기준 · 출발일·인원·시즌에 따라 변동), `.price-grid` 바로 아래에 참고가·변동 안내 한 줄 추가. 다른 섹션 변경 없음. QA: `work/golfrich/gh-pages-qa-package-2027-01-01/package.png`.
- 2027-01-01 `#package` 중복 옛 안내 문구 1줄 삭제 — 포함/불포함 아래 「※ 4인 기준이며 2인 출발 시 변동될 수 있습니다. 환율·계약 시점에 따라 달라질 수 있습니다.」 제거, 새 참고가·변동 안내 줄(`2027-01-01 기준 4인 1인당 참고가...`)만 유지. 다른 섹션 변경 없음. QA: `work/golfrich/gh-pages-qa-package-note-2027-01-01/`.
- 2027-01-02 푸터 `관계사 Onward Desk` 링크 교체 — `https://sites.google.com/view/onwarddesk/홈` → `https://onwarddesk.netlify.app`, 라벨 `온워드데스크` (imp_10 보완, 1줄). 허브(`hub/index.html`)의 구 링크는 이번 범위 외로 그대로 둠.
- 2027-01-02 `#package` 하단에 「카톡 빠른 견적 안내」 박스 추가 — 4가지 안내(희망 출발일·기간 / 인원수 / 항공 포함 여부 / 원하는 골프장·호텔 스타일), 요금 변동 안내 1줄, 카톡 채널 버튼(`https://pf.kakao.com/_mxdqkX/chat`). 가격·사업자 정보·푸터·다른 섹션 변경 없음. QA: `work/golfrich/gh-pages-qa-kakao-guide-2027-01-02/`.
- 2027-01-02 `#organization` 조직도 「계열」 표기 삭제 — 제목·리드·aria-label·alt·캡션 `계열·연구소` → `협력·연구소`, `온워드데스크(계열·디지털 템플릿)` → `온워드데스크(디지털 템플릿)`. 조직도 이미지(`assets/org-chart-2027.png`, `work/make_org_chart_public_photos.py`)도 제목 `㈜골프리치 · 협력·연구소 조직도`, `㈜골프리치·총괄 본부장`, `별도 사업자 146-63-00451`로 재생성. 링크·다른 섹션 변경 없음. 허브(`hub/index.html`)의 「계열 · 연구소」·「계열사」는 이번 범위 외로 그대로 둠. QA: `work/golfrich/gh-pages-qa-org-clean-2027-01-02/`.
- 2027-01-02 통합 앱(`/hub/`) 계열·관계사 표기 정리 — `계열 · 연구소` → `협력 · 연구소`, `디지털 템플릿 · 계열사` → `디지털 템플릿 · 별도 사업자`, `관계사 · ONWARD DESK` → `별도 사업자 · ONWARD DESK`, `운영: 온워드데스크(㈜골프리치 계열사)` → `운영: 온워드데스크(별도 사업자)`, 메타 설명·`manifest.json`의 `관계사` → `별도 사업자`. 서비스워커 캐시 `golfrich-hub-v3` → `v4`. 링크·기능·가격·레이아웃 변경 없음.
- 2027-01-02 `#local`에 땅헹끼(ตั้ง เฮง กี่) 카오만가이 컴팩트 카드 1장 추가 — 태국식당, ★ 4.1, 카오만가이 60밧(보통 ธรรมดา 기준), 영업 매일 07:30~14:30·목요일 휴무, 전체 31곳. 다른 섹션 변경 없음.
- 2027-01-02 `#local` 기존 She9 restaurant 카드 보강(중복 추가 아님) — 소개 `태극기가 걸린 시라차 한식당. 땅헹끼 인근 · 오크우드에서 걸어 4분.`, meta에 영업시간 `월~금 11:00~22:00 · 토~일 11:00~23:00`·전화 `+66 91 757 4567` 추가. ★ 4.6·가격대·주소 그대로, 전체 31곳 유지.
