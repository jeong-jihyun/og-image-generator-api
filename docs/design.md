# 설계 요약
한장카드(CARDSHOT) — 주소 하나로 공유 미리보기 한 장. 블로그·쇼핑몰·문서 사이트 운영자가 이미지 주소 하나만 페이지에 넣으면 제목·로고·배경이 들어간 소셜 공유용 미리보기 이미지(1200×630)를 받는 API의 설계. 운영자는 관리 화면에서 템플릿을 고르고 색·글꼴·로고를 정한 뒤, 페이지마다 제목만 바꿔 부른다. 같은 요청은 캐시에서 바로 돌려주고, 등록한 도메인에서 온 요청만 그린다. 사용자가 올린 로고 외에는 외부 이미지를 가져오지 않는다. 월 1,000장까지 무료, 그 이상은 생성량 기준 월 구독으로 판다. Cloudflare Workers 무료 한도와 오픈소스 이미지 렌더링 라이브러리의 라이선스는 출시 전에 확인한다. 모바일 서비스.

## 저장소 원래 내용 (보존)
- 원래 docs/README.md: [PRJ-0323] OG 이미지(소셜 미리보기) 자동 생성 API 서비스
- 원래 설명: 블로그·쇼핑몰·문서 사이트가 URL만 호출하면 제목·로고가 들어간 공유용 미리보기 이미지를 받는 API를 만들어 호출량 기준 구독 판매. 근거(추정): 같은 용도의 유료 서비스(Templated 등)가 이미 운영되어 수요는 확인되나 시장 크기는 확인 못함. 무자본 이유: Cloudflare Workers 무료 티어와 오픈소스 OG 라이브러리로 구현. 출처: https://templated.io/use-cases/automate-og-image-generation , https://dev.to/pwrst/building-a-dynamic-og-image-generator-with-cloudflare-workers-edge-powered-social-cards-made-5eba 설계 문서: https://docs.google.com/document/d/1Aao390cwHK6C9LMsc8JJ-03TVO-q04Zo3XIk4GjZcBI/edit

## 모바일 서비스 설계 (docs 산출물, 첫 구현 기준)
- 코드가 아직 없어 app/core.js 엔진부터 새로 만든다.
- 디자인: 주요색 #3A2D63 + 강조색 #FFE0B8, Pretendard, 카드 18px, 하단 탭 5개(현황 / 템플릿 / 요청 / 요금제 / 설정).
- 자세한 내용: UI·기능정의서·API·디자인시스템 docx 4종, 모바일 프로토타입 html, 디자인 이미지 3장.
