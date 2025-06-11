# 🗄 Database 설계

이 문서는 실시간 상품 가격 비교 서비스의 데이터베이스 설계를 설명합니다.

## 📌 1. ERD 다이어그램

아래 ERD 다이어그램은 프로젝트에서 사용하는 테이블들의 관계를 나타냅니다.

![ERD 다이어그램](https://github.com/user-attachments/assets/ab8e9dea-b41d-4de5-be4a-ff026e787dd4)



## 📌 2. 테이블 목록

<html><head></head><body>
테이블명 | 설명
-- | --
users | 사용자 정보를 저장하는 테이블
stores | 쇼핑몰(스토어) 정보를 저장
categories | 상품 카테고리 정보 저장
products | 상품의 기본 정보 저장
product_prices | 상품의 가격 정보 (스토어별, 시점별) 저장
product_images | 상품 이미지 URL 저장
price_alerts | 가격 알림 설정 내역 저장

</body></html>

## 📌 3. 테이블 상세 구조
### `user` 테이블

### `product` 테이블

## 📌 4. 테이블 관계 설명
