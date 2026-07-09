# 모카포트 원페이지 홈페이지 디자인 가이드

> 목적: 앞서 제작한 동네 카페 **「모카포트」 원페이지 홈페이지 디자인 시안**을 동일한 톤앤매너로 재현하기 위한 디자인 명세서입니다.  
> 범위: 디자인 구현 기준, 섹션 구성, 이미지 사용 규칙, 타이포그래피, 컬러, 레이아웃, UI 요소, 반응형 방향을 포함합니다.

---

## 1. 디자인 콘셉트

### 핵심 키워드

- 심플한 프리미엄 카페 웹사이트
- 따뜻한 동네 카페 감성
- 여백이 넓은 에디토리얼 레이아웃
- 크림 화이트 배경 + 커피 브라운 포인트
- 사진 중심의 감성적인 원페이지 구성

### 전체 인상

모카포트 홈페이지는 온라인 주문이나 회원 기능을 강조하는 상업적 UI가 아니라,  
카페의 분위기와 메뉴, 위치 정보를 조용하고 세련되게 소개하는 **브랜드 소개형 원페이지 홈페이지**입니다.

방문자는 첫 화면에서 카페의 분위기를 느끼고, 아래로 스크롤하며 추천 메뉴, 영업시간, 위치, 인스타그램 정보를 자연스럽게 확인합니다.

---

## 2. 페이지 구조

원페이지는 아래 순서로 구성합니다.

```text
[Hero / First View]
카페 이름 + 대표 이미지 + 짧은 소개 문장

[Menu]
커피 2종 + 디저트 2종 카드형 소개

[Information / Location]
영업시간 + 위치 지도 + 지도 보기 버튼

[Instagram]
인스타그램 링크 + 미니 갤러리
```

---

## 3. 필수 콘텐츠

### 반드시 포함할 내용

1. 카페 이름과 대표 사진
2. 메뉴 소개
   - 커피 2종
   - 디저트 2종
3. 영업시간과 위치
   - 지도 이미지
   - 지도 보기 버튼 또는 링크
4. 인스타그램 링크

### 포함하지 않을 내용

- 온라인 주문 기능
- 장바구니
- 결제
- 회원가입
- 로그인
- 예약 시스템
- 복잡한 이벤트 배너

---

## 4. 사용 이미지 기준

첨부 이미지는 아래 역할로 사용합니다.

| 이미지 | 사용 위치 | 역할 |
|---|---|---|
| 히어로 섹션 이미지.jpeg | 첫 화면 Hero | 대표 분위기 이미지 |
| 카페라떼.jpeg | 메뉴 카드 | 커피 메뉴 1 |
| 아메리카노.jpeg | 메뉴 카드 | 커피 메뉴 2 |
| 딸기케이크.jpeg | 메뉴 카드 | 디저트 메뉴 1 |
| 스콘.jpeg | 메뉴 카드 | 디저트 메뉴 2 |
| 지도.jpg | 위치 섹션 | 카페 위치 안내 |

### 이미지 처리 방식

- Hero 이미지는 화면 상단 전체 폭으로 크게 사용합니다.
- Hero 이미지 위에는 어두운 반투명 오버레이를 적용해 흰색 텍스트가 잘 보이게 합니다.
- 메뉴 이미지는 동일한 비율과 크기의 카드 안에 정렬합니다.
- 음식 사진은 과도하게 크롭하지 않고, 접시와 여백이 보이도록 배치합니다.
- 지도 이미지는 둥근 모서리 카드 안에 넣어 고급스럽게 보이게 합니다.

---

## 5. 컬러 시스템

### Primary Colors

| 용도 | 컬러명 | HEX |
|---|---|---|
| 메인 포인트 | Coffee Brown | `#7A4E2D` |
| 진한 텍스트 | Deep Espresso | `#2B1D16` |
| 보조 텍스트 | Warm Gray | `#7B7068` |
| 배경 | Cream White | `#FAF7F2` |
| 섹션 배경 | Soft Ivory | `#FFFDF9` |
| 라인/구분선 | Warm Beige Line | `#E6D8C8` |

### 사용 비율

```text
Cream / Ivory 배경     70%
Deep Espresso 텍스트   15%
Coffee Brown 포인트    10%
Warm Beige 라인        5%
```

### 컬러 사용 원칙

- 배경은 흰색이 아닌 아주 따뜻한 크림 톤을 사용합니다.
- 버튼, 아이콘, 소제목, 얇은 라인은 Coffee Brown 계열로 통일합니다.
- 본문은 검정색보다 부드러운 Deep Espresso 컬러를 사용합니다.
- 과한 색상 추가는 금지합니다.

---

## 6. 타이포그래피

### 추천 폰트

한국어 웹 구현 시 아래 조합을 권장합니다.

```css
font-family: "Noto Serif KR", "Noto Sans KR", serif;
```

또는 더 모던하게 구현할 경우:

```css
font-family: "Pretendard", "Noto Sans KR", sans-serif;
```

### 타이포그래피 방향

- Hero의 카페 이름은 크고 여유 있게 배치합니다.
- 섹션 제목은 중앙 정렬을 기본으로 합니다.
- 메뉴명은 약간 굵고 따뜻한 브라운 컬러를 사용합니다.
- 설명 문장은 작고 부드러운 회색 계열로 처리합니다.

### 권장 크기

| 요소 | Desktop | Mobile |
|---|---:|---:|
| Hero Title | 64–80px | 42–52px |
| Hero Tagline | 20–24px | 16–18px |
| Section Label | 14px | 12px |
| Section Title | 34–42px | 28–32px |
| Menu Title | 20px | 18px |
| Body Text | 15–17px | 14–16px |
| Button Text | 15–16px | 14–15px |

---

## 7. 레이아웃 시스템

### 전체 페이지

```css
body {
  background: #FAF7F2;
  color: #2B1D16;
}
```

### 최대 콘텐츠 폭

```css
.container {
  max-width: 1180px;
  margin: 0 auto;
  padding: 0 40px;
}
```

### 섹션 간격

```css
section {
  padding: 96px 0;
}
```

모바일에서는:

```css
section {
  padding: 64px 0;
}
```

---

## 8. Hero Section

### 구성

- 배경: 카페 내부 대표 이미지
- 이미지 위 어두운 오버레이
- 좌측 정렬 텍스트
- 큰 카페명: `모카포트`
- 짧은 소개 문장 2줄
- 하단 중앙에 아래 방향 화살표 아이콘

### 텍스트 예시

```text
모카포트

동네 골목, 커피 한 잔의 여유
당신의 일상에 따뜻한 쉼표가 되겠습니다.
```

### 스타일 규칙

```css
.hero {
  min-height: 760px;
  background-image: linear-gradient(
      rgba(30, 20, 12, 0.46),
      rgba(30, 20, 12, 0.46)
    ),
    url("./images/히어로 섹션 이미지.jpeg");
  background-size: cover;
  background-position: center;
  display: flex;
  align-items: center;
}

.hero-title {
  color: #FFFFFF;
  font-size: 72px;
  font-weight: 500;
  letter-spacing: -0.04em;
}

.hero-copy {
  color: rgba(255,255,255,0.86);
  font-size: 21px;
  line-height: 1.8;
}
```

### Hero 디자인 주의점

- 텍스트는 반드시 왼쪽에 배치합니다.
- 텍스트가 사진의 복잡한 부분과 겹치면 오버레이를 조금 더 진하게 합니다.
- 과한 버튼은 넣지 않습니다.
- 첫 화면은 “판매”보다 “분위기”가 먼저 느껴져야 합니다.

---

## 9. Menu Section

### 섹션 제목

```text
MENU
오늘의 추천 메뉴
```

### 메뉴 카드 구성

| 메뉴명 | 분류 | 설명 |
|---|---|---|
| 카페 라떼 | 커피 | 고소한 우유와 에스프레소의 조화 |
| 아메리카노 | 커피 | 깔끔하고 깊은 풍미의 한 잔 |
| 딸기 케이크 | 디저트 | 신선한 딸기와 부드러운 생크림 |
| 베리 스콘 | 디저트 | 겉은 바삭, 속은 촉촉한 스콘 |

### 레이아웃

Desktop: 4열 그리드  
Tablet: 2열 그리드  
Mobile: 1열 또는 2열 그리드

```css
.menu-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 28px;
}

.menu-card {
  text-align: center;
}

.menu-card img {
  width: 100%;
  aspect-ratio: 1 / 1.18;
  object-fit: cover;
  border-radius: 6px;
  background: #F8F5EF;
}

.menu-name {
  margin-top: 24px;
  color: #7A4E2D;
  font-size: 20px;
  font-weight: 600;
}

.menu-desc {
  margin-top: 10px;
  color: #7B7068;
  font-size: 15px;
  line-height: 1.7;
}
```

### 메뉴 카드 주의점

- 카드 테두리를 과하게 넣지 않습니다.
- 그림자는 아주 약하게만 사용하거나 생략합니다.
- 음식 사진은 동일한 톤과 비율로 보이게 정렬합니다.
- 가격은 이번 시안에서는 넣지 않습니다.

---

## 10. Information / Location Section

### 구성

왼쪽: 영업시간  
오른쪽: 위치 지도

Desktop에서는 2열, Mobile에서는 1열로 쌓습니다.

### 영업시간 텍스트

```text
INFORMATION
영업시간

매일 10:00 - 21:00
언제든 편하게 찾아주세요.
```

### 위치 텍스트

```text
LOCATION
위치

모카포트
동교로 23길 45

[지도 보기]
```

### 스타일 예시

```css
.info-location {
  border-top: 1px solid #E6D8C8;
  border-bottom: 1px solid #E6D8C8;
  background: #FFFDF9;
}

.info-layout {
  display: grid;
  grid-template-columns: 0.9fr 1.6fr;
  gap: 80px;
}

.hours-card {
  background: #FAF7F2;
  border-radius: 18px;
  padding: 36px;
  box-shadow: 0 18px 40px rgba(72, 47, 29, 0.06);
}

.map-card img {
  width: 100%;
  border-radius: 18px;
  display: block;
}

.map-button {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  margin-top: 24px;
  padding: 14px 42px;
  border-radius: 999px;
  background: #7A4E2D;
  color: #FFFFFF;
  text-decoration: none;
  font-size: 15px;
  font-weight: 600;
}
```

### 구현 시 주의점

- 지도는 실제 지도 기능이 아니라 이미지와 링크형 버튼으로 표현합니다.
- 온라인 주문 버튼과 혼동되지 않도록 CTA는 `지도 보기` 하나만 둡니다.
- 위치 정보는 카페 소개에 필요한 수준으로만 간결하게 보여줍니다.

---

## 11. Instagram Section

### 구성

- 좌측: 인스타그램 아이콘 + 계정명
- 우측: 작은 이미지 썸네일 4개
- 배경: 따뜻한 아이보리 톤

### 텍스트 예시

```text
Instagram
@mokapot.cafe

일상 속 모카포트의 순간들을 만나보세요.
```

### 스타일 예시

```css
.instagram-section {
  background: linear-gradient(180deg, #FFFDF9 0%, #F4E9DA 100%);
  padding: 80px 0 96px;
}

.instagram-layout {
  display: grid;
  grid-template-columns: 0.8fr 1.4fr;
  gap: 64px;
  align-items: center;
}

.instagram-id {
  font-size: 26px;
  color: #2B1D16;
}

.instagram-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 18px;
}

.instagram-grid img {
  width: 100%;
  aspect-ratio: 1 / 1;
  object-fit: cover;
  border-radius: 8px;
}
```

---

## 12. 버튼 스타일

### 기본 버튼

```css
.button-primary {
  background: #7A4E2D;
  color: #FFFFFF;
  border-radius: 999px;
  padding: 14px 40px;
  font-size: 15px;
  font-weight: 600;
  border: none;
  cursor: pointer;
  transition: all 0.25s ease;
}

.button-primary:hover {
  background: #5F3A20;
  transform: translateY(-1px);
}
```

### 버튼 사용 위치

- `지도 보기` 버튼에만 사용합니다.
- Hero에는 별도 버튼을 넣지 않아도 됩니다.
- 메뉴 카드에는 주문 버튼을 넣지 않습니다.

---

## 13. 반응형 기준

### Breakpoints

```css
/* Tablet */
@media (max-width: 1024px) {}

/* Mobile */
@media (max-width: 768px) {}

/* Small Mobile */
@media (max-width: 480px) {}
```

### Tablet

```css
.menu-grid {
  grid-template-columns: repeat(2, 1fr);
}

.info-layout,
.instagram-layout {
  grid-template-columns: 1fr;
}
```

### Mobile

```css
.container {
  padding: 0 22px;
}

.hero {
  min-height: 680px;
  background-position: center;
}

.hero-title {
  font-size: 46px;
}

.hero-copy {
  font-size: 16px;
}

.menu-grid {
  grid-template-columns: 1fr;
  gap: 36px;
}

.instagram-grid {
  grid-template-columns: repeat(2, 1fr);
}
```

---

## 14. 구현용 HTML 구조 예시

```html
<main class="mokapot-page">
  <section class="hero">
    <div class="container hero-content">
      <h1>모카포트</h1>
      <p>
        동네 골목, 커피 한 잔의 여유<br />
        당신의 일상에 따뜻한 쉼표가 되겠습니다.
      </p>
    </div>
  </section>

  <section class="menu-section">
    <div class="container">
      <div class="section-heading">
        <span>MENU</span>
        <h2>오늘의 추천 메뉴</h2>
      </div>

      <div class="menu-grid">
        <article class="menu-card">
          <img src="./images/카페라떼.jpeg" alt="카페 라떼" />
          <h3>카페 라떼</h3>
          <p>고소한 우유와 에스프레소의 조화</p>
        </article>

        <article class="menu-card">
          <img src="./images/아메리카노.jpeg" alt="아메리카노" />
          <h3>아메리카노</h3>
          <p>깔끔하고 깊은 풍미의 한 잔</p>
        </article>

        <article class="menu-card">
          <img src="./images/딸기케이크.jpeg" alt="딸기 케이크" />
          <h3>딸기 케이크</h3>
          <p>신선한 딸기와 부드러운 생크림</p>
        </article>

        <article class="menu-card">
          <img src="./images/스콘.jpeg" alt="베리 스콘" />
          <h3>베리 스콘</h3>
          <p>겉은 바삭, 속은 촉촉한 스콘</p>
        </article>
      </div>
    </div>
  </section>

  <section class="info-location">
    <div class="container info-layout">
      <div class="hours-block">
        <span>INFORMATION</span>
        <h2>영업시간</h2>
        <div class="hours-card">
          <p>매일 10:00 - 21:00</p>
          <small>언제든 편하게 찾아주세요.</small>
        </div>
      </div>

      <div class="location-block">
        <span>LOCATION</span>
        <h2>위치</h2>
        <div class="map-card">
          <img src="./images/지도.jpg" alt="모카포트 위치 지도" />
        </div>
        <a class="map-button" href="#" aria-label="지도 보기">지도 보기</a>
      </div>
    </div>
  </section>

  <section class="instagram-section">
    <div class="container instagram-layout">
      <div class="instagram-info">
        <span class="instagram-icon">◎</span>
        <p>Instagram</p>
        <strong>@mokapot.cafe</strong>
        <small>일상 속 모카포트의 순간들을 만나보세요.</small>
      </div>

      <div class="instagram-grid">
        <img src="./images/히어로 섹션 이미지.jpeg" alt="모카포트 카페 내부" />
        <img src="./images/카페라떼.jpeg" alt="모카포트 라떼" />
        <img src="./images/딸기케이크.jpeg" alt="모카포트 딸기 케이크" />
        <img src="./images/스콘.jpeg" alt="모카포트 스콘" />
      </div>
    </div>
  </section>
</main>
```

---

## 15. 전체 CSS 예시

```css
:root {
  --coffee-brown: #7A4E2D;
  --deep-espresso: #2B1D16;
  --warm-gray: #7B7068;
  --cream-white: #FAF7F2;
  --soft-ivory: #FFFDF9;
  --warm-line: #E6D8C8;
}

* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: "Noto Serif KR", "Noto Sans KR", serif;
  background: var(--cream-white);
  color: var(--deep-espresso);
}

img {
  max-width: 100%;
}

.container {
  max-width: 1180px;
  margin: 0 auto;
  padding: 0 40px;
}

.hero {
  min-height: 760px;
  background-image: linear-gradient(
      rgba(30, 20, 12, 0.48),
      rgba(30, 20, 12, 0.48)
    ),
    url("./images/히어로 섹션 이미지.jpeg");
  background-size: cover;
  background-position: center;
  display: flex;
  align-items: center;
}

.hero h1 {
  margin: 0 0 32px;
  color: #fff;
  font-size: 72px;
  font-weight: 500;
  letter-spacing: -0.04em;
}

.hero p {
  margin: 0;
  color: rgba(255, 255, 255, 0.86);
  font-size: 21px;
  line-height: 1.8;
}

.menu-section {
  padding: 96px 0 108px;
  background: var(--soft-ivory);
}

.section-heading {
  text-align: center;
  margin-bottom: 56px;
}

.section-heading span,
.info-layout span {
  color: var(--coffee-brown);
  font-size: 14px;
  letter-spacing: 0.08em;
}

.section-heading h2,
.info-layout h2 {
  margin: 14px 0 20px;
  font-size: 38px;
  font-weight: 500;
  letter-spacing: -0.04em;
}

.section-heading::after,
.hours-block h2::after,
.location-block h2::after {
  content: "";
  display: block;
  width: 48px;
  height: 1px;
  background: var(--coffee-brown);
}

.section-heading::after {
  margin: 0 auto;
}

.menu-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 28px;
}

.menu-card {
  text-align: center;
}

.menu-card img {
  width: 100%;
  aspect-ratio: 1 / 1.18;
  object-fit: cover;
  border-radius: 6px;
  background: #F8F5EF;
}

.menu-card h3 {
  margin: 24px 0 10px;
  color: var(--coffee-brown);
  font-size: 20px;
  font-weight: 600;
}

.menu-card p {
  margin: 0;
  color: var(--warm-gray);
  font-size: 15px;
  line-height: 1.7;
}

.info-location {
  padding: 76px 0 86px;
  background: var(--soft-ivory);
  border-top: 1px solid var(--warm-line);
  border-bottom: 1px solid var(--warm-line);
}

.info-layout {
  display: grid;
  grid-template-columns: 0.9fr 1.6fr;
  gap: 80px;
}

.hours-card {
  margin-top: 42px;
  background: var(--cream-white);
  border-radius: 18px;
  padding: 36px;
  box-shadow: 0 18px 40px rgba(72, 47, 29, 0.06);
}

.hours-card p {
  margin: 0 0 22px;
  font-size: 18px;
  color: var(--deep-espresso);
}

.hours-card small {
  color: var(--warm-gray);
  font-size: 14px;
}

.map-card {
  margin-top: 32px;
  overflow: hidden;
  border-radius: 18px;
}

.map-card img {
  width: 100%;
  display: block;
}

.map-button {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  margin: 24px auto 0;
  padding: 14px 42px;
  border-radius: 999px;
  background: var(--coffee-brown);
  color: #fff;
  text-decoration: none;
  font-size: 15px;
  font-weight: 600;
}

.instagram-section {
  padding: 80px 0 96px;
  background: linear-gradient(180deg, #FFFDF9 0%, #F4E9DA 100%);
}

.instagram-layout {
  display: grid;
  grid-template-columns: 0.8fr 1.4fr;
  gap: 64px;
  align-items: center;
}

.instagram-info p {
  margin: 0 0 8px;
  font-size: 20px;
}

.instagram-info strong {
  display: block;
  margin-bottom: 28px;
  font-size: 26px;
  font-weight: 500;
}

.instagram-info small {
  color: var(--warm-gray);
  font-size: 15px;
}

.instagram-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 18px;
}

.instagram-grid img {
  width: 100%;
  aspect-ratio: 1 / 1;
  object-fit: cover;
  border-radius: 8px;
}

@media (max-width: 1024px) {
  .menu-grid {
    grid-template-columns: repeat(2, 1fr);
  }

  .info-layout,
  .instagram-layout {
    grid-template-columns: 1fr;
  }
}

@media (max-width: 768px) {
  .container {
    padding: 0 22px;
  }

  .hero {
    min-height: 680px;
  }

  .hero h1 {
    font-size: 46px;
  }

  .hero p {
    font-size: 16px;
  }

  .menu-section,
  .info-location,
  .instagram-section {
    padding: 64px 0;
  }

  .menu-grid {
    grid-template-columns: 1fr;
    gap: 36px;
  }

  .instagram-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}
```

---

## 16. 구현 체크리스트

### 콘텐츠 체크

- [ ] 카페명 `모카포트`가 Hero에 크게 들어갔는가
- [ ] 대표 이미지가 첫 화면에 사용되었는가
- [ ] 커피 메뉴 2종이 들어갔는가
- [ ] 디저트 메뉴 2종이 들어갔는가
- [ ] 영업시간 `매일 10:00 - 21:00`이 들어갔는가
- [ ] 위치 `동교로 23길 45`가 들어갔는가
- [ ] 지도 이미지와 `지도 보기` 버튼이 있는가
- [ ] 인스타그램 `@mokapot.cafe`가 들어갔는가

### 제외 기능 체크

- [ ] 온라인 주문 버튼이 없는가
- [ ] 회원가입 버튼이 없는가
- [ ] 로그인 버튼이 없는가
- [ ] 장바구니 UI가 없는가

### 디자인 체크

- [ ] 배경이 따뜻한 크림/아이보리 톤인가
- [ ] 포인트 컬러가 커피 브라운 계열로 통일되었는가
- [ ] Hero 텍스트가 사진 위에서 잘 읽히는가
- [ ] 메뉴 카드 4개의 이미지 크기와 간격이 일정한가
- [ ] 지도 섹션이 과하지 않고 고급스럽게 보이는가
- [ ] 전체적으로 여백이 충분한가
- [ ] 모바일에서도 섹션 순서가 자연스럽게 이어지는가

---

## 17. 최종 구현 방향

이 디자인은 기능이 많은 카페 플랫폼이 아니라,  
**동네 카페의 분위기와 브랜드 이미지를 소개하는 원페이지 웹사이트**입니다.

따라서 구현 시 가장 중요한 기준은 다음 세 가지입니다.

1. 첫 화면에서 카페의 감성이 바로 느껴질 것
2. 메뉴와 위치 정보가 단순하고 빠르게 이해될 것
3. 전체 디자인이 조용하고 고급스럽게 유지될 것

불필요한 기능을 추가하지 말고, 사진·여백·타이포그래피만으로 프리미엄한 인상을 완성합니다.
