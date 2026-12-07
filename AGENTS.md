# arcrush.kr — 건축 포트폴리오 웹 아카이브

류민석(홍익대 건축학과)의 졸업 포트폴리오 사이트다. 교수와 설계사무소 실무자가 읽는다.
사용자에게는 한국어로 답한다. 최종 제출은 2026-12-11이고, 그 뒤 이 사이트로 PDF를 만든다.

## 구조
- Astro 7 정적 사이트, Node 24. 명령은 `npm run dev`, `npm run build`, `npm run preview`뿐이다.
- `main`에 푸시하면 Cloudflare Pages가 https://arcrush.kr 에 바로 공개한다.
- `src/styles/tokens.css`: 색, 글자 크기, 간격의 기준. 값은 여기서만 정한다.
- `src/layouts/ProjectLayout.astro`: 작품 페이지 공통 틀. 작품별 강조색(`--accent`)을 덮어쓴다.
- `src/data/works.ts`: 작품 목록과 순서. 06은 페이지가 없고 https://sim.arcrush.kr 로 연결된다.
- `src/pages/works/*.astro`: 작품 페이지 5개. `src/components/works/<slug>/`: 그 작품만 쓰는 부품.
- `src/components/common/`: Figure, Stats, Sequence, SiteNav, Wordmark.
- `public/works/`: 도면과 렌더 이미지(약 80MB, jpg 152장).

## Git
- `review/antigravity` 브랜치에서만 커밋한다. `main`에 커밋, 병합, 푸시하지 않는다.
- 푸시는 사용자가 그 자리에서 요청할 때만 한다.
- 커밋 하나에는 한 가지 변경만 담고, 메시지는 한국어로 "무엇을 왜"를 적는다.

## 바꾸지 않는 것
- 본문 문구, 캡션, 수치(치수, 축척, 방위, 수위, 면적, 구조 성능). 오타가 보여도 고치지 말고 보고한다.
- 도면과 렌더의 내용. 이미지는 용량과 형식만 바꿀 수 있고, 자르거나 보정하지 않는다.
- 작품 순서, 키워드, 물음, 강조색.
- 확인하지 않은 설계 내용을 새로 만들지 않는다. 자료가 없으면 사용자에게 묻는다.

## 서식
- 흰 바탕(#ffffff), 글자 #231f20, 글꼴 Paperlogy 200·300·400(`public/fonts/`).
- 강조색은 작품마다 하나다: 01 #3366CC, 02 #7A5C45, 03 #5E7F5B, 04 #C08A2E, 05 #D4322C, 06 #FF7A1A.
- 새 색, 새 글꼴, 그림자, 둥근 모서리, 그라데이션을 더하지 않는다.
- 국문은 "~다" 체로 쓰고 `word-break: keep-all`을 유지한다.

## 표현 원칙
- 렌더와 영상의 캡션에 AI 표시를 하지 않는다.
- 페이지에는 현재 안만 싣는다. 빠진 안이나 부족했던 사정을 적지 않는다.
- 타인의 사진, 출처를 모르는 지도와 항공사진을 쓰지 않는다.
- 이메일, 프로필 사진, 크레딧 실명은 의도해서 공개한 것이다. 지우지 않는다.

## 끝났다고 말하기 전에
- `npm run build`가 오류와 경고 없이 끝나는지 확인한다.
- 고친 페이지를 `npm run preview`로 열어 1440px와 390px 폭에서 본다.
- 확인하지 못한 항목은 확인하지 못했다고 적는다.
