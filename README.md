# AdaptSCM

기업 어댑트의 상품 통합 관리 대시보드

## 주요 기능

| 영역 | 설명 |
| --- | --- |
| **재고 (Stock)** | 재고 엑셀 업로드 → 국가·일자별 집계 및 저장된 뷰 조회, S3 직접 업로드(Presigned URL), 업로드 파일 관리 |
| **출고 (Shipment)** | 출고 원본 데이터 집계, 거래처·채널 매핑, 국가별 출고 매트릭스 |
| **발주 · 입고 (Order)** | 발주 등록/수정/삭제, 엑셀 일괄 import, 입고 라인 관리 |
| **상품마스터 (Item)** | SKU 매핑 업로드·편집, 해외 전용 SKU 지정, 상품마스터 스프레드시트(추가 컬럼 지원), SKU 힌트 조회 |
| **인증 (Auth)** | 관리자 인증번호 기반 JWT 로그인, 세션 연장, 최초 관리자 계정 자동 생성 |

지원 국가: 한국 · 미국 · 대만 · 홍콩 · 일본 · 싱가포르/말레이시아 · 독일 · 영국 · 호주 · 아랍 · 동남아 · 태국

## 기술 스택

- **Backend**: Python, FastAPI, SQLAlchemy, PostgreSQL, pandas / openpyxl, boto3(S3), python-jose(JWT)
- **Frontend**: React 18, Vite, axios, ExcelJS / SheetJS, lucide-react
- **Desktop**: Tauri 2 (Windows NSIS / MSI 설치 파일)
- **Infra**: Docker Compose, Nginx, AWS EC2 · S3 · SSM, GitHub Actions, Docker Hub

## 디렉토리 구조

```
AdaptSCM/
├── .github/
│   ├── workflows/
│   │   └── docker.yml                  # CI/CD: 이미지 빌드·푸시 → SSM으로 EC2 배포
│   └── pull_request_template.md
│
├── backend/                            # FastAPI 서버
│   ├── main.py                         # 앱 엔트리포인트, 라우터 등록, /health
│   ├── Dockerfile
│   ├── domains/                        # 도메인별 모듈 (models / routers / schemas / services)
│   │   ├── auth/                       # 인증
│   │   │   ├── dependencies.py         #   JWT 인증 의존성
│   │   │   ├── lifecycle/bootstrap.py  #   최초 관리자 계정 생성
│   │   │   ├── models/user_models.py   #   user_accounts
│   │   │   ├── routers/auth.py         #   /api/auth (access-code, extend, me)
│   │   │   ├── schemas/auth.py
│   │   │   └── services/               #   admin_access, jwt_tokens, password_hashing, user_account
│   │   ├── stock/                      # 재고
│   │   │   ├── models/stock.py         #   uploaded_files, inventory_rows, inventory_aggregates
│   │   │   ├── routers/stock.py        #   업로드·집계·뷰·파일 관리
│   │   │   ├── schemas/stock.py
│   │   │   └── services/               #   stock_aggregate, stock_persistence
│   │   ├── shipment/                   # 출고
│   │   │   ├── models/shipment.py      #   shipment_matrix_rows
│   │   │   ├── routers/shipment.py     #   /shipment
│   │   │   ├── schemas/shipment.py
│   │   │   └── services/               #   shipment_aggregate, shipment_matrix,
│   │   │                               #   shipment_persistence, shipment_vendor_channel_maps
│   │   ├── order/                      # 발주 · 입고
│   │   │   ├── models/order.py         #   purchase_orders, purchase_inbound_lines
│   │   │   ├── routers/order.py        #   /purchase-orders
│   │   │   ├── schemas/order.py
│   │   │   └── services/purchase_order.py
│   │   └── item/                       # 상품마스터 · SKU 매핑
│   │       ├── models/item.py          #   item, item_mapping, item_master_extra_column
│   │       ├── routers/item.py         #   /mappings, /sku-hint
│   │       ├── schemas/item.py
│   │       └── services/               #   item_mapping, item_mapping_resolve, item_master
│   └── shared/                         # 공통 모듈
│       ├── branding.py                 #   API 접두사 (/api/adaptscm)
│       ├── sku.py                      #   SKU 정규화 유틸
│       ├── config/                     #   runtime(환경변수), sheets(시트 설정)
│       ├── db/                         #   base(DeclarativeBase), session(엔진·세션·스키마 초기화)
│       └── storage/s3_client.py        #   S3 업로드·Presigned URL
│
├── frontend/                           # React + Vite
│   ├── src/
│   │   ├── main.jsx                    # 진입점
│   │   ├── App.jsx                     # 메인 화면 (재고·출고·발주 탭)
│   │   ├── AuthGate.jsx                # 인증번호 로그인 · 세션 관리
│   │   ├── ItemMasterTab.jsx           # 상품마스터 스프레드시트
│   │   ├── apiClient.js                # axios 인스턴스 · 토큰 처리
│   │   └── styles.css
│   ├── public/image/                   # 업로드 가이드 이미지
│   ├── src-tauri/                      # Tauri 데스크톱 앱
│   │   ├── src/                        #   main.rs, lib.rs
│   │   ├── capabilities/default.json   #   권한 설정
│   │   ├── icons/                      #   앱 아이콘
│   │   ├── tauri.conf.json             #   창·번들 설정
│   │   ├── Cargo.toml
│   │   ├── Cargo.lock
│   │   └── build.rs
│   ├── index.html
│   ├── vite.config.js                  # 개발 프록시 (/api → 백엔드)
│   ├── nginx.conf                      # 운영용 Nginx 설정
│   ├── Dockerfile
│   ├── .dockerignore
│   ├── app-icon.png
│   ├── app-icon-square.png
│   ├── package.json
│   └── package-lock.json
│
├── .gitignore
├── .dockerignore
├── docker-compose.yml                  # database(local) · backend · frontend
├── requirements.txt                    # Python 의존성
├── WEB_RUN.md                          # 웹 실행 · 배포 가이드
└── DESKTOP_RUN.md                      # 데스크톱(Tauri) 빌드 가이드
```

## ERD

실선은 외래키(FK), 점선은 FK 없이 `sku` 등 값으로 연결되는 논리적 관계입니다.

```mermaid
erDiagram
    item ||--o{ item_mapping : "item_id (FK)"
    item_master_extra_column ||..o{ item : "field_key → extra_fields"
    uploaded_files ||--o{ inventory_rows : "uploaded_file_id (FK)"
    purchase_orders ||--o{ purchase_inbound_lines : "purchase_order_id (FK)"
    item_mapping }o..o{ inventory_rows : "sku"
    item_mapping }o..o{ inventory_aggregates : "sku"
    item_mapping }o..o{ shipment_matrix_rows : "sku"
    item_mapping }o..o{ purchase_orders : "sku"

    user_accounts {
        uuid id PK
        string email UK
        string password_hash
        string status
        boolean is_admin
        timestamptz created_at
    }

    item {
        uuid id PK
        string kr_name "상품명"
        string brand
        string representative_code "대표코드"
        string barcode
        string category
        string segment "구분"
        string mkt_priority
        string version
        string stock_category "재고구분"
        string fcst_grade
        string stock_grade
        date release_date
        string release_month
        string code_registered_at
        string kr_grade
        string us_grade
        string tw_grade
        string hk_grade
        string jp_grade
        json extra_fields "사용자 정의 열 값"
        timestamptz upload_updated_at
        timestamptz manual_updated_at
        timestamptz updated_at
    }

    item_mapping {
        uuid id PK
        uuid item_id FK
        string country_code
        string sku_type
        string name
        string sku "UK(country_code, sku_type, sku)"
        timestamptz updated_at
    }

    item_master_extra_column {
        uuid id PK
        string field_key UK
        string label
        int sort_order
        timestamptz created_at
    }

    uploaded_files {
        uuid id PK
        string original_name
        string stored_name
        string s3_bucket
        text s3_key
        string country_type
        string country_code
        date base_date
        string uploaded_by
        int size
        string status
        text error_message
        string file_domain
        string shipment_sheet_key
        timestamptz uploaded_at
    }

    inventory_rows {
        uuid id PK
        uuid uploaded_file_id FK
        string sku
        string description
        string supplier
        string level
        string warehouse
        text vendor_raw
        timestamp shipment_order_at
        numeric quantity
        date row_snapshot_date
        string row_country_code
        timestamptz uploaded_at
    }

    inventory_aggregates {
        uuid id PK
        string country_code
        date base_date
        string sku
        string description
        string supplier
        string level
        string warehouse
        numeric total_quantity
        int aggregation_version
        string source_domain
        timestamptz uploaded_at
    }

    shipment_matrix_rows {
        uuid id PK
        string channel_sheet "UK(channel_sheet, data_year, sku)"
        int data_year
        string sku
        string mkt_priority
        string category
        json monthly_totals
        json daily_totals
        timestamptz updated_at
    }

    purchase_orders {
        uuid id PK
        date order_date "UK(erp_po_number, sku, order_date)"
        string order_date_note
        string erp_po_number
        string product_type
        string sku
        string brand
        string product_name
        string manufacturer
        numeric total_quantity
        date delivery_available_date
        date expected_inbound_date
        timestamptz created_at
    }

    purchase_inbound_lines {
        uuid id PK
        uuid purchase_order_id FK
        int line_no "UK(purchase_order_id, line_no)"
        string ref_code
        date delivery_available_date
        date expected_inbound_date
        date actual_inbound_date
        string actual_inbound_note
        text line_memo
        numeric quantity
        string inbound_status
        timestamptz created_at
    }
```





