# 🗄 Database 설계

이 문서는 실시간 상품 가격 비교 서비스의 데이터베이스 설계를 설명합니다.

## 📌 1. ERD 다이어그램

아래 ERD 다이어그램은 프로젝트에서 사용하는 테이블들의 관계를 나타냅니다.

![ERD 다이어그램](https://github.com/user-attachments/assets/ab8e9dea-b41d-4de5-be4a-ff026e787dd4)



## 📌 2. 테이블 목록


|테이블명 | 설명|
|------ | ---|
|users | 사용자 정보를 저장하는 테이블|
|stores | 쇼핑몰(스토어) 정보를 저장|
|categories | 상품 카테고리 정보 저장|
|products | 상품의 기본 정보 저장|
|product_prices | 상품의 가격 정보 (스토어별, 시점별) 저장|
|product_images | 상품 이미지 URL 저장|
|price_alerts | 가격 알림 설정 내역 저장|


## 📌 3. 테이블 관계 및 주요 컬럼

### 1. users
PK: id

컬럼: email, password, created_at, updated_at

관계: price_alerts와 1:N 관계

### 2. stores
PK: id

컬럼: name, homepage_url, logo_url

관계: product_prices와 1:N 관계

### 3. categories
PK: id

컬럼: name

관계: products와 1:N 관계

### 4. products
PK: id

컬럼: name, category_id, created_at, updated_at

관계: product_images, product_prices, price_alerts와 각각 1:N 관계

### 5. product_prices
PK: id

FK: product_id, store_id

컬럼: price, checked_at

### 6. product_images
PK: id

FK: product_id

컬럼: image_url, priority

### 7. price_alerts
PK: id

FK: user_id, product_id

컬럼: target_price, is_active, created_at
