# 현원대륙 쿠폰 목록

게임이 `coupons.json` 을 읽어 쿠폰을 확인합니다. 이 파일만 고쳐 저장하면 빌드 없이 몇 분 안에 반영됩니다.

## 새 쿠폰 넣기
1. PC에서 해시 만들기: `python tools/coupon_hash.py 쿠폰번호`
2. 나온 해시를 `coupons` 목록에 한 줄 추가 (쉼표 주의)

## 칸 설명
- hash: 쿠폰 번호 해시 (번호 자체는 적지 않음)
- group: 같은 group 은 계정당 한 번만 (비우면 번호마다 한 번)
- title / body: 우편 제목·내용
- gems 보석, yc 영철, tickets 영웅 소환권, stones 강화석, scrolls 스킬 비급, ore 녹색 광물
- tk: [영웅, 성물, 펫] 소환권 / key: [황금 광맥, 단련의 화로, 선조의 서고, 신수의 제단] 열쇠
- hero: 영웅 id (예: unit_g03_11 섬영)
- until: 이 날짜까지 사용 가능 (YYYY-MM-DD, 비우면 무기한)
