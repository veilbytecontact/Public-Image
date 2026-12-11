# 공개 에셋

토스 미니앱의 공유 카드(OG 이미지)처럼 공개돼도 되는 이미지만 둡니다.

- `tax-saver-kr/og-main.png` — 연말정산 절세계산기 대표 공유 썸네일 (1200×630)
- `tax-saver-kr/badges/{badge.id}.png` — 절세 배지 22종 공유 카드 (각 1200×630)

배지 카드의 이름·공유 한 줄·달성 조건은 앱의 `src/lib/badges.ts` 값과 같고,
카드 그림은 앱 화면과 같은 SVG(`src/lib/badgeArt.ts`)를 그대로 래스터화합니다.
