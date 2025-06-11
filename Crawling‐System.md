# 크롤링 시스템 문서

- [!크롤링 프로젝트](https://github.com/seunghyeon-tak/shopping_mall_crawling)

## 📌 개요

본 시스템은 G마켓, 11번가, 옥션에서 상품 가격, 이미지, 링크 등을 주기적으로 수집하여 실시간 가격 비교 및 알림 기능에 활용하기 위한 크롤링 프로그램입니다.

## 🧱 기술 스택

- Python 3.x
- Selenium + Chrome WebDriver (동적 렌더링 처리)
- BeautifulSoup (선택적으로 사용 가능)
- MySQL (pymysql)
- dotenv: DB 설정 및 환경 변수 관리
- requests: 11번가 API 사용 시 활용

## 🔁 작동 흐름

keywords.txt 파일에서 검색 키워드 로드

쇼핑몰별 크롤러 호출 (search_gmarket_with_selenium, search_11st_with_selenium, search_auction_with_selenium)

셀렉터(selectors.json) 기반으로 상품 정보 추출 (제목, 가격, 링크, 이미지)

DB 내 스토어/카테고리 ID 조회 또는 생성

상품 ID를 추출하고, 상품 상세 정보(11번가만)를 API로 수집

상품 정보, 이미지, 가격을 각각 DB 테이블에 저장

## 🗂️ 주요 파일 설명

|파일명 | 설명|
|-- | --|
|crawler_11st.py | 11번가 크롤링 로직 및 API 연동 포함|
|crawler_gmarket.py | G마켓 크롤링 로직|
|crawler_auction.py | 옥션 크롤링 로직|
|common.py | 공통 함수 모음 (DB 저장, 셀렉터 로딩, 드라이버 설정 등)|
|selectors.json | 사이트별 CSS 셀렉터 정의|
|keywords.txt | 크롤링 대상 키워드 목록|

## 📄 주요 함수 설명

- search_*_with_selenium(keyword, max_results) : 사이트별 크롤링 함수
- get_or_create_id(cursor, table, name) : 중복 검사 후 ID 조회/생성
- save_product, save_image, save_price : DB 저장 함수
- parse_price() : 문자열에서 가격만 추출
- classify_category() : 키워드 기반 카테고리 매핑
- extract_product_id_from_link() : 리디렉션 포함 링크에서 productId 추출 (11번가)
- get_11st_key_features() : 11번가 상품 스펙 API 호출

## ⚠️ 예외 및 로그 처리

- 가격 파싱 실패 시 [❗] 로그 출력 후 건너뜀
- 상품 단위 파싱 실패는 [⚠️]로 로깅, 전체 실패는 [🚨]로 구분
- API 호출 실패, 드라이버 예외 등도 세분화하여 로그 처리

## 💡 향후 개선 사항

- 셀렉터 변경 시 자동 감지 기능
- 실패 로그 저장 및 Slack/메일 알림 연동
- 크롤링 결과 정합성 검증 및 중복 제거 로직 강화
- Headless 브라우저 클러스터링을 통한 속도 향상

## 🗺️ ERD 연계

크롤링 결과는 다음 테이블에 저장됩니다:

- products: 상품 기본 정보
- product_prices: 가격 정보
- product_images: 대표 이미지
- stores, categories: 참조용 메타 테이블

