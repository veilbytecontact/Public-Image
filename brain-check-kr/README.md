# 공개 에셋

토스 미니앱의 공유 카드(OG 이미지)처럼 공개돼도 되는 이미지만 둡니다.

- `brain-check-kr/og-challenge.png` — 1분 두뇌 체크 도전장 공유 썸네일 (1200×630)
- `brain-check-kr/badges/{badge.id}.png` — 1분 두뇌 체크 업적 배지 22종 공유 카드 (각 1200×630)

배지 카드는 앱의 `src/lib/share.ts`가 `badgeOgImageUrl(badge.id)` 로 만들어
`Share.createLink({ ogImageUrl })` 에 넘깁니다. 배지 목록·이름은 앱의 `src/lib/badges.ts`와 같습니다.
