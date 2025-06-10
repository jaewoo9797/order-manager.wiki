```mermaid
erDiagram
    users {
        UUID id PK
        VARCHAR name
        TIMESTAMP created_at
        TIMESTAMP updated_at
    }
    products {
        UUID id PK
        VARCHAR name
        VARCHAR category
        INTEGER price
        TEXT description
        TIMESTAMP created_at
        TIMESTAMP updated_at
    }
    inventoryies {
        UUID product_id PK
        INTEGER quantity
        INTEGER safety_stock
        TIMESTAMP last_updated
        TIMESTAMP updated_at
    }
    orders {
        UUID id PK
        UUID user_id FK
        VARCHAR status
        TIMESTAMP created_at
        TIMESTAMP updated_at
    }
    order_item {
        UUID id PK
        UUID order_id FK
        UUID product_id FK
        INTEGER quantity
        INTEGER unit_price
    }
    notifications{
        UUID id PK
        UUID user_id FK
        TEXT content
        BOOLEAN read_flag
        TIMESTAMP created_at
        TIMESTAMP updated_at
    }

    users ||--o{ orders  : places
    orders  ||--|{ order_item : contains
    products ||--o{ order_item : includes
    products ||--|| inventoryies : stocks
    users ||--o{ notifications: receives
```

## 데이터 설명
### users
컬럼명 | 타입 | 설명
-- | -- | --
id | BIGINT | 사용자 식별자 (PK, GENERATED ALWAYS AS IDENTITY)
created_at | TIMESTAMP WITH TIME ZONE | 계정 생성 일시
updated_at | TIMESTAMP WITH TIME ZONE | 계정 정보 최종 수정 일시
name | VARCHAR(50) | 사용자 이름

### products
컬럼명 | 타입 | 설명
-- | -- | --
id | BIGINT | 상품 식별자(PK)
name | VARCHAR(200) | 상품명
category | VARCHAR(100) | 카테고리
price | INTEGER | 단가
description | TEXT | 상품 상세 설명
created_at | TIMESTAMP | 상품 등록 일시

### inventories

컬럼명 | 타입 | 설명
-- | -- | --
product_id | BIGINT | 상품 식별자(PK, FK → products.id)
quantity | INTEGER | 현재 재고 수량
safety_stock | INTEGER | 안전 재고 수량(이하일 경우 재고 보충 알림 트리거)
last_updated | TIMESTAMP | 재고 최종 갱신 일시


### orders
컬럼명 | 타입 | 설명
-- | -- | --
id | BIGINT | 주문 식별자(PK)
user_id | BIGINT | 주문자 식별자(FK → users.id)
status | VARCHAR(20) | 주문상태 (CREATED, PAID, SHIPPED)
created_at | TIMESTAMP | 주문 생성 일시
last_updated | TIMESTAMP | 재고 상태 최종 변경 일시

### order_items
컬럼명 | 타입 | 설명
-- | -- | --
id | BIGINT | 주문-상품 식별자
order_id | BIGINT | 주문 식별자(FK → orders.id)
product_id | BIGINT | 상품 식별자(FK → product.id)
quantity | INTEGER | 주문 수량
unit_price | INTEGER | 해당 시점 상품 단가 (상품 가격 변동 대응)

### notifications
컬럼명 | 타입 | 설명
-- | -- | --
id | BIGINT | 알림 식별자 (PK, GENERATED ALWAYS AS IDENTITY)
created_at | TIMESTAMP WITH TIME ZONE | 알림 생성 일시
updated_at | TIMESTAMP WITH TIME ZONE | 알림 정보 최종 수정 일시
user_id | BIGINT | 알림 수신자 식별자 (FK → users.id)
content | TEXT | 알림 내용

