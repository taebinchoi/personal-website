---
title: 온라인 서점 장바구니 UX 개선 연구
titleEn: Improving Cart UX in an Online Bookstore
order: 1
year: "2026"
tools: BigQuery, Python
type: { ko: 데이터 기반 UX 연구, en: Data-driven UX research }
keywords:
  ko: 장바구니 이탈, 쿠폰 표시, 퍼널 분석, A/B 테스트, 몬테카를로 시뮬레이션
  en: Cart abandonment, Coupon display, Funnel analysis, A/B testing, Monte Carlo simulation
stack:
  - label: Data
    items:
      ko: BigQuery SQL(GA4 공개 샘플), App Store·Google Play 리뷰
      en: BigQuery SQL (GA4 public sample), App Store / Google Play reviews
  - label: Analysis
    items:
      ko: 퍼널 분석, 리뷰 분류, 휴리스틱 평가
      en: Funnel analysis, Review classification, Heuristic evaluation
  - label: Simulation
    items:
      ko: NumPy, SciPy(몬테카를로, z검정, 검정력, 손익분기점)
      en: NumPy, SciPy (Monte Carlo, z-test, power, break-even)
  - label: Design
    items:
      ko: 장바구니 화면 시안, A/B 테스트 설계
      en: Cart UI mockups, A/B test plan
en: |
  While buying a book online, I once nearly paid without noticing the coupon section. That experience led to this personal study, which asks whether showing coupon savings in the cart would lead more people to start checkout. Using Kyobo Book Centre as a case, I redesigned the cart screen and planned an experiment to test its effect.

  Kyobo's usage logs are not public, so I analyzed the public log of the Google Merchandise Store in BigQuery instead. Of the 12,545 users who added an item to their cart, only 45% started checkout, the largest drop-off in the purchase process. To find out why, I classified 346 app reviews of Kyobo and YES24 and went through Kyobo's cart and checkout screens myself. I found that the discount from a coupon the user already has does not appear in the cart and only shows up at checkout.

  Based on these findings, I designed three versions of the cart. The first shows the price with the user's coupon already applied. The second also compares coupons the user has not claimed yet and recommends the one with the largest discount. The third uses a progress bar to show that the discount grows with the order total.

  Since I could not run an experiment with real users, I used Monte Carlo simulation to calculate the profit from each design and the number of users an experiment would need. Assuming the share of users who start checkout rises by 2 percentage points, the first design increased profit by about 4% over the current cart. The second, however, earned about 2% less than the first because of its higher discount costs. Based on these results, I proposed starting with the first design, which adds little discount cost. This rise is only an assumption drawn from earlier studies, so the actual effect still needs to be confirmed with an A/B test.
gallery:
  - src: ./bookstore-cart-ux/funnel-ko.png
    srcEn: ./bookstore-cart-ux/funnel-en.png
    alt: 구매 단계별 이용자 수 막대그래프. 장바구니 담기 12,545명, 결제 시작 5,657명(45%), 결제 정보 입력 3,655명(65%), 구매 2,915명(80%).
    caption: { ko: "구매 단계별 이용자 수", en: "Users at Each Purchase Step" }
    credit: { ko: "GA4 공개 샘플", en: "GA4 public sample" }
  - src: ./bookstore-cart-ux/simulation-ko.png
    srcEn: ./bookstore-cart-ux/simulation-en.png
    alt: 결제 시작 비율 상승 폭에 따른 이익 변화 선그래프. 2%p 상승할 때 1차 화면은 4.4% 증가, 2차 화면은 1.8% 감소.
    caption: { ko: "이익 변화 시뮬레이션", en: "Simulated Change in Profit" }
    credit: { ko: "몬테카를로, 20,000번 반복", en: "Monte Carlo, 20,000 runs" }
  - src: ./bookstore-cart-ux/cart-current.png
    alt: 현재 장바구니 화면을 단순화해 재구성한 그림. 결제 예정 금액 36,220원만 표시되어 있다.
    caption: { ko: "현재 화면", en: "Current Cart" }
    credit: { ko: "단순화하여 재구성", en: "Simplified reconstruction" }
  - src: ./bookstore-cart-ux/cart-1.png
    alt: 1차 화면. 결제 예정 금액 아래에 보유 쿠폰을 적용한 금액 35,220원을 표시했다.
    caption: { ko: "1차 화면, 보유 쿠폰을 적용한 금액", en: "1st Design, Price After Coupon" }
    credit: { ko: "시안", en: "Mockup" }
  - src: ./bookstore-cart-ux/cart-2.png
    alt: 2차 화면. 보유 쿠폰 적용 금액과 함께 받으면 2,000원 더 할인되는 쿠폰과 받기 버튼을 표시했다.
    caption: { ko: "2차 화면, 할인이 가장 큰 쿠폰 안내", en: "2nd Design, Largest Discount Available" }
    credit: { ko: "시안", en: "Mockup" }
  - src: ./bookstore-cart-ux/cart-3.png
    alt: 3차 화면. 주문 금액에 따른 할인 단계 막대와 추가할 책, 하단에 고정된 결제 금액을 표시했다.
    caption: { ko: "3차 화면, 할인 단계 표시", en: "3rd Design, Discount by Order Total" }
    credit: { ko: "시안", en: "Mockup" }
credits:
  ko: "자료: Google Analytics 4 공개 샘플(BigQuery), App Store·Google Play 앱 리뷰, 교보문고 2025년 감사보고서(DART)"
  en: "Data: Google Analytics 4 obfuscated sample ecommerce (BigQuery), App Store / Google Play reviews, Kyobo Book Centre 2025 audit report (DART)"
links:
  - label: { ko: "보고서 (PDF)", en: "Report (PDF, Korean)" }
    href: /files/bookstore-cart-ux-report.pdf
    hrefMobile: /report/bookstore-cart-ux/
  - label: GitHub
    href: https://github.com/taebinchoi/onlinebookstore-ux
---

온라인 서점에서 책을 사다가 쿠폰 항목을 보지 못하고 그냥 결제할 뻔한 적이 있다. 이 경험을 계기로, 쿠폰 할인을 장바구니에서 미리 보여주면 결제를 시작하는 이용자가 늘어날지 알아보는 개인 연구를 시작했다. 교보문고를 사례로 장바구니 화면을 새로 설계하고, 그 효과를 검증할 실험을 계획했다.

교보문고의 이용 기록은 공개되어 있지 않아, 대신 Google 굿즈 쇼핑몰의 공개 로그를 BigQuery로 분석했다. 장바구니에 상품을 담은 이용자 12,545명 중 결제를 시작한 비율은 45%⁠였으며, 구매 과정 중 이 단계에서 이탈이 가장 많았다. 이어서 이탈의 원인을 찾기 위해 교보문고와 예스24의 앱 리뷰 346개를 분류하고, 교보문고의 장바구니와 결제 화면을 직접 점검했다. 그 결과 이미 보유한 쿠폰의 할인이 장바구니에는 표시되지 않고, 결제 화면에서야 나타난다는 점을 확인했다.

이를 바탕으로 장바구니 화면을 세 가지로 설계했다. 1차 화면은 보유 쿠폰을 적용한 금액을 미리 보여준다. 2차 화면은 아직 받지 않은 쿠폰까지 비교해 할인이 가장 큰 쿠폰을 안내한다. 3차 화면은 주문 금액이 커질수록 할인도 커진다는 점을 막대로 보여준다.

실제 이용자를 대상으로 실험할 수는 없었기 때문에, 몬테카를로 시뮬레이션으로 화면별 이익과 실험에 필요한 인원을 계산했다. 결제 시작 비율이 2%p 오른다고 가정했을 때, 1차 화면의 이익은 현재 화면보다 약 4% 늘었다. 반면 2차 화면은 할인 비용이 커져 1차 화면보다 이익이 약 2% 줄었다. 이에 따라 할인 비용 부담이 적은 1차 화면부터 실험하는 방안을 제안했다. 다만 2%p는 선행 연구를 참고해 가정한 값이므로, 실제 효과는 A/B 테스트로 확인해야 한다.
