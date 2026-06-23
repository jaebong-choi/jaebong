# 영어권 어학연수 안내 페이지

_Started 2026-06-23 06:42 UTC_

---

## User

영국과 캐나다, 호주, 뉴질랜드 등 영어권 어학연수의 특징과 비교, 그리고 도시별 특징과 추천하는 종로유학원 매니저의 팁이 들어간 안내 랜딩 페이지.  EDM유학센터 페이지와 종로유학원의 안내 페이지를 기본으로 여러가지 요소들을 바탕으로 제작 합니다.

- edm유학센터(경쟁업체) : https://www.edmuhak.com/
- 종로유학원 (자회사) : https://www.coei.com/

단기/ 장기 어학연수를 알아보는 학생에게 눈에 띄는 사이트를 제작 합니다.
중간중간 의견을 물어 선택하며 제작 합니다.

## Assistant

_[tool: list_files]_

_[tool: read_file]_

_[tool: read_file]_

_[tool: list_files]_

_[tool: list_files]_

_[tool: list_files]_

_[tool: list_files]_

_[tool: read_file]_

_[tool: read_file]_

디자인 시스템(종로유학원 — Airbnb 스타일)과 마케팅 랜딩 템플릿을 모두 확인했습니다. 영어권 어학연수 비교 + 도시별 특징 + 매니저 팁이 담긴 랜딩 페이지를 만들기 전에, 방향을 정하기 위해 몇 가지 여쭤볼게요.

_[tool: questions_v2]_

## User

Questions answered:
- countries: 영국, 캐나다, 호주, 뉴질랜드, 미국, 몰타, 필리핀
- main_focus: 국가별 한눈 비교표(비용·비자·기간), 도시별 특징 카드, 매니저 추천 팁/코멘트, 무료 상담 유도(CTA)
- audience: 전 연령 포괄
- term: 둘 다 균형 있게
- manager_tip: 별도 '매니저 한마디' 섹션 모음
- variations: 히어로 2~3안
- vibe: 둘을 섞은 하이브리드
- extra: 개인 프로필이 잘 드러나도록 제작 합니다.
학생의 리뷰 들이 들어가 신뢰도를 높이도록 합니다.
종로유학원의 네이버지도 각 리뷰들도 참고해 주세요.

## Assistant

개인 프로필 명함을 확인했습니다. 매니저 사진을 분리해서 쓸 수 있는지 이미지를 살펴볼게요.

_[tool: view_image]_

_[tool: image_metadata]_

명함을 확인했습니다 — 최재봉 상담팀장(대구지사) 개인 페이지로 만들겠습니다. 사진을 깔끔한 프로필로 쓸 수 있게 인물 부분을 원형으로 잘라내겠습니다.

_[tool: run_script]_

_[tool: list_files]_

_[tool: list_files]_

_[tool: copy_files]_

_[tool: run_script]_

_[tool: view_image]_

_[tool: view_image]_

Circular avatar is clean. Let me fix the portrait to drop the purple footer band.

_[tool: run_script]_

_[tool: read_file]_

_[tool: list_files]_

_[tool: copy_files]_

_[tool: read_file]_

_[tool: list_files]_

_[tool: read_file]_

_[tool: read_file]_

_[tool: read_file]_

_[tool: read_file]_

_[tool: read_file]_

_[tool: read_file]_

_[tool: read_file]_

디자인 시스템·컴포넌트·토큰·프로필을 모두 확인했습니다. 설계 방향을 정리하고 페이지를 만들겠습니다.

**디자인 시스템 적용 방향**
- 컬러: 따뜻한 화이트 베이스 + warm-gray, **Vermilion #E73C28**은 CTA·강조에만, 별점은 Warm Gold, 정보 요소에 Sky 절제
- 타입: Inter + Noto Sans KR, 헤드라인 800~900 / 음수 자간
- 카드 16px 라운드 + 부드러운 warm 그림자, pill 버튼
- 섹션 배경은 화이트/서브틀(#FAF9F8) 2색 + 인버스(#2A2629) 통계 띠

**구성**: 헤더 → 히어로(시안 A/B/C 실시간 전환) → 국가 7개국 한눈 비교표 → 도시별 카드 → 단기 vs 장기 → 최재봉 팀장 프로필 & '매니저 한마디' → 학생 후기 → 무료상담(연락처) → 푸터

_[tool: update_todos]_

_[tool: dc_write]_

_[tool: show_html]_

_[tool: show_html]_

_[tool: save_screenshot]_

_[tool: save_screenshot]_

_[tool: show_to_user]_

_[tool: save_screenshot]_

_[tool: get_webview_logs]_

_[tool: sleep]_

_[tool: save_screenshot]_

Preview pane isn't responding to direct screenshots in this environment — I'll hand off to verification, which opens and checks it.

_[tool: ready_for_verification]_

완성했습니다. 최재봉 팀장 개인 페이지로, 헤더 → 히어로 → 7개국 비교표 → 도시별 카드 → 단기·장기 가이드 → 매니저 프로필·한마디 → 학생 후기 → 무료상담(연락처 연동) → 푸터 구성입니다.

**바로 봐주실 부분 — 히어로 시안 선택**
화면 하단 중앙의 **"히어로 시안 A/B/C"** 버튼으로 실시간 전환됩니다:
- **A 프로필형** — 좌측 카피 + 우측 최재봉 팀장 프로필 카드 (개인 프로필 강조, 기본값)
- **B 사진형** — 풀블리드 도시 사진 + 헤드라인 (에어비앤비 몰입형)
- **C 비교형** — 7개국 플래그 프리뷰 (비교 강조)

어느 시안이 가장 마음에 드시나요? 정해주시면 스위쳐는 제거하고 그 안으로 확정하겠습니다.

**확인·교체가 필요한 항목**
- **사진**: 전부 임시 placeholder입니다 — 각 도시/히어로 실제 사진으로 교체 예정
- **비용·비자 수치**: 대략치로 작성했습니다. 실제 기준으로 검수해 주세요
- **후기**: 신뢰도용 예시 6건입니다. 네이버 지도 실제 리뷰는 제가 가져올 수 없어, 실제 문구를 주시면 그대로 반영하겠습니다
- 비교 국가에 **미국·몰타·필리핀**까지 7개국 모두 포함했습니다 (요청대로)

다음으로 무엇을 조정할까요? 시안 선택, 비용표 수치, 후기 내용 중 알려주세요.

## User

사진이 너무 국가별 다른 사진이 들어갔는데 수정을 하기 위해서는 어떤 방법이 있을까?

## Assistant

사진 교체는 크게 세 가지 방법이 있어요.

**1. 실제 사진 직접 업로드 (가장 추천)**
런던·토론토·시드니 등 원하시는 도시 사진을 상단 Import 메뉴로 올려주시면, 카드에 정확히 1:1로 매칭해 넣어드립니다. 종로유학원이 보유한 현지/학교 실사진을 쓰면 신뢰도도 가장 높습니다. (히어로 배경 사진도 같은 방식)

**2. 무료 스톡(Unsplash) 실제 도시 사진으로 제가 교체**
업로드가 번거로우시면, 각 도시의 실제 사진(런던 빅벤, 시드니 오페라하우스 등)을 무료 스톡에서 골라 바로 넣어드릴 수 있어요. 지금 picsum은 시드값으로 "랜덤" 사진이 나오는 구조라 도시와 무관한 게 문제인데, 이걸 도시별 실사진 URL로 바꾸는 방식입니다.

**3. 임시로 유지 + 나중에 교체**
지금은 그대로 두고, 레이아웃·문구를 먼저 확정한 뒤 마지막에 한 번에 교체.

---
가장 빠른 건 **2번**(제가 바로 적용)이고, 가장 정확한 건 **1번**(실사진 업로드)입니다.

어떻게 할까요?
- "2번으로 해줘" → 제가 8개 도시 + 히어로 사진을 실제 도시 사진으로 지금 교체
- 사진을 업로드해 주시면 → 그 사진으로 정확히 매칭
- 특정 도시만 바꾸고 싶으시면 → 도시명만 알려주세요

## User

2번으로 해줘. 일단 임시로 넣고 나중에 변경을 하던지 할게

## Assistant

2번으로 진행할게요. picsum은 키워드와 무관한 랜덤 사진이라, 도시명 키워드로 실제 사진을 주는 소스로 교체하겠습니다. 먼저 해당 소스가 이 환경에서 잘 뜨는지 한 장 테스트해볼게요.직접 외부 URL 테스트는 막혀 있어서, 후보 이미지 소스들을 한 페이지에 띄워 어떤 게 뜨는지 확인해볼게요.

_[tool: write_file]_

_[tool: web_fetch]_

_[tool: show_to_user]_

_[tool: sleep]_

_[tool: save_screenshot]_

loremflickr가 **lock 파라미터를 붙이면** 잘 뜨고 토픽도 정확합니다 — 시드니는 오페라하우스/하버브리지가 제대로 나왔어요. lock 없는 첫 요청은 간헐적으로 실패하네요. 도시별로 lock을 붙여 재확인해볼게요.

_[tool: write_file]_

_[tool: show_to_user]_

_[tool: sleep]_

_[tool: save_screenshot]_

loremflickr는 안정적으로 뜨지만, 단일 키워드는 풍경 대신 인물 사진이 걸리는 경우가 많네요(토론토·멜버른·오클랜드·보스턴). 도시 풍경이 잘 나오도록 `skyline` 키워드 + lock 값을 여러 개 비교해서 좋은 조합을 고를게요.

_[tool: write_file]_

_[tool: show_to_user]_

_[tool: sleep]_

_[tool: save_screenshot]_

_[tool: sleep]_

_[tool: save_screenshot]_

`<city>,skyline` 키워드로 도시 풍경이 잘 나옵니다. 나머지 도시(멜버른·오클랜드·보스턴·세부)도 확인할게요.

_[tool: save_screenshot]_

`<city>,skyline`로 전부 도시 풍경이 잘 나옵니다. 좋은 lock 값을 골라 9곳을 한 번에 교체하겠습니다.

_[tool: dc_html_str_replace]_

_[tool: dc_html_str_replace]_

_[tool: dc_html_str_replace]_

_[tool: dc_html_str_replace]_

_[tool: dc_html_str_replace]_

_[tool: dc_html_str_replace]_

_[tool: dc_html_str_replace]_

_[tool: dc_html_str_replace]_

_[tool: dc_html_str_replace]_

9곳 모두 교체했습니다. 테스트 파일을 정리하고 결과를 확인할게요.

_[tool: delete_file]_

_[tool: ready_for_verification]_

도시 사진을 전부 실제 도시 풍경으로 교체했습니다 (`도시명,skyline` 키워드 + 검증된 lock 값):

- 🇬🇧 런던 · 🇨🇦 토론토/밴쿠버 · 🇦🇺 시드니/멜버른 · 🇳🇿 오클랜드 · 🇺🇸 보스턴 → 각 도시 스카이라인
- 🇵🇭 세부 → 해변 사진
- 히어로 B(사진형) 배경 → 공항/출국 테마

이제 picsum 랜덤이 아니라 도시와 맞는 사진이 들어갑니다. 첫 로딩 때는 한두 장이 살짝 늦게 뜰 수 있어요(외부 무료 스톡 특성).

언제든 실사진으로 정확히 교체하시려면 사진만 업로드해 주시면 됩니다. 다음으로 히어로 시안(A/B/C) 확정이나 다른 수정 도와드릴까요?

## User

Add tweakable controls to 영어권 어학연수 안내.dc.html (declare with dc_set_props, read via this.props): study this design and add a tweaks panel with two or three expressive controls that reshape the feel, not single-property pixel-pushing

## Assistant

먼저 사용자가 직접 편집한 부분을 확인하기 위해 파일을 읽겠습니다.

_[tool: read_file]_

이제 사용자 편집(매니저 사진 크기)은 그대로 두고, 느낌을 바꾸는 표현형 트윅 3개를 추가하겠습니다: **히어로 스타일**, **강조 색조**, **사진 분위기**.

먼저 props를 선언합니다.

_[tool: dc_set_props]_

Now the logic class — drive hero/accent/photo from props:

_[tool: dc_js_str_replace]_

Now the template — helmet filter rules, root wrapper hooks, and remove the now-redundant floating switcher:

_[tool: dc_html_str_replace]_

_[tool: dc_html_str_replace]_

_[tool: dc_html_str_replace]_

히어로 스타일은 이제 트윅 패널이 담당하므로 작업용 플로팅 스위쳐는 제거했습니다. 검증할게요.

_[tool: ready_for_verification]_

트윅 패널에 표현형 컨트롤 3개를 추가했습니다 (우측 상단 톱니 아이콘):

- **히어로 스타일** — 프로필형 / 사진형 / 비교형: 첫 화면 전체를 바꿉니다 (기존 작업용 스위쳐를 정식 트윅으로 승격)
- **강조 색조** — 버밀리언 / 스카이 / 골드: CTA·강조·뱃지 등 강조 색을 페이지 전체에서 한 번에 전환 (모두 디자인 시스템 내 색상)
- **사진 분위기** — 컬러 / 따뜻하게 / 흑백: 모든 사진 톤을 한 번에 변경

세 가지 모두 픽셀 단위가 아니라 페이지 전체의 인상을 바꾸는 컨트롤입니다. 직접 편집하신 매니저 사진 크기는 그대로 유지했어요.

