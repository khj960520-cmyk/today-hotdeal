# 🔥 오늘의 핫딜·꿀템 (today-hotdeal)

생활꿀템·가성비 특가를 매일 한 페이지로 모아 보여주는 **모바일 퍼스트** 핫딜 보드입니다.

- 공개 주소: https://khj960520-cmyk.github.io/today-hotdeal/
- 상품 목록은 `deals.json` 하나로 관리합니다. 이 파일만 갱신하면 페이지가 그대로 반영됩니다.
- 모든 구매 링크는 쿠팡 파트너스 단축 URL(`link.coupang.com`)이며, 페이지 상단·하단에 대가성 문구를 고정 표기합니다.

## 구조

```
index.html      # 화면 (deals.json을 fetch해서 렌더링, 카테고리 탭)
deals.json      # 오늘의 상품 데이터
images/         # 상품 대표 이미지 (로컬 저장)
```

## deals.json 형식

```json
{
  "date": "2026-11-29",
  "dateLabel": "11월 29일 (일)",
  "updatedAt": "2026-11-29T16:30:00+09:00",
  "disclosure": "이 페이지는 쿠팡 파트너스 활동의 일환으로, 이에 따른 일정액의 수수료를 제공받습니다.",
  "deals": [
    {
      "id": 1,
      "category": "계절템",
      "tag": "겨울 필수",
      "name": "상품명",
      "hook": "한 줄 추천 포인트",
      "priceLabel": "25,800원",
      "price": 25800,
      "originalPrice": 82800,
      "discount": 68,
      "rating": 4.5,
      "reviews": 364,
      "shipping": "로켓배송 · 내일 도착",
      "image": "images/deal-1.png",
      "url": "https://link.coupang.com/a/..."
    }
  ]
}
```

> 이 페이지는 쿠팡 파트너스 활동의 일환으로, 이에 따른 일정액의 수수료를 제공받습니다.
