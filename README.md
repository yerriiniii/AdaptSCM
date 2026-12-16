# AdaptSCM
### 국가별로 분산된 상품 코드를 통합하고 재고·출고·발주 데이터를 일원화하는 글로벌 상품 관리 시스템
<br><br><br>

## 📌 프로젝트 개요
- 개발 기간 &nbsp; | &nbsp; 2026.03 ~ 2026.08
- 개발 인원 &nbsp; | &nbsp;1인 개인 프로젝트
- 담당 범위 &nbsp; | &nbsp; 요구사항 분석, DB 설계, 백엔드·프론트엔드 개발, 인프라 구축 및 배포
<br><br><br>

## 🛠️ 기술 스택
- **Backend**: Python, FastAPI, SQLAlchemy, PostgreSQL, pandas / openpyxl, boto3(S3), python-jose(JWT)
- **Frontend**: React 18, Vite, axios, ExcelJS / SheetJS, lucide-react
- **Infra**: Docker Compose, Nginx, AWS EC2 · S3 · SSM, GitHub Actions, Docker Hub
<br><br><br>

## ✨ 주요 기능
1️⃣ 상품 등록 및 국가별 SKU 통합 관리
- 대표 상품을 기준으로 국가별 상품코드(SKU) 통합 관리
- 신규 상품 및 국가별 SKU 개별 등록·엑셀 일괄 등록
- 상품 등록용 엑셀 템플릿 다운로드
- 기존 상품 정보와의 매핑 충돌 감지 및 상세 충돌 리포트 제공
- 재고·출고·발주 데이터 집계 전 미등록 상품코드 검증 및 집계 제외
- 지원 국가: 한국 · 미국 · 대만 · 홍콩 · 일본 · 싱가포르/말레이시아 · 독일 · 영국 · 호주 · 아랍 · 동남아 · 태국 

2️⃣ 통합 상품 검색 및 상품 마스터 관리
- 상품명 또는 국가별 상품코드 기반 통합 검색
- 동일 상품에 연결된 국가별 SKU 통합 조회 및 비교
- 브랜드, 상품명, 대표코드, 코드 버전, 마케팅 등급 등 상품 정보 조회 및 수정
- 사용자 정의 열 추가·삭제를 통한 상품 관리 항목 확장

3️⃣ 가용재고 조회 및 국가별 재고 비교
- 국가별 대용량 재고 엑셀 파일 업로드
- 한국 및 해외 11개국의 가용재고 통합 관리
- 국가별·상품별·기준일별 가용재고 조회 및 집계
- 동일 기준일의 상품별 국가 간 가용재고 비교

4️⃣ 출고량 집계 및 판매처별 출고 추이 분석
- 출고 내역 엑셀 업로드를 통한 출고량 자동 집계
- 판매처별 집계 채널 자동 분류(쿠팡, 올리브영, B2B, 해외몰 등)
- 미분류 판매처의 집계 채널 직접 지정
- 전체 출고량 및 월별·상품별·판매처별 출고 현황 조회
- 출고량 변화 추이 차트 시각화

5️⃣ 발주 및 입고 일정 관리
- 발주 내역 개별 등록 및 엑셀 일괄 등록
- 상품코드 입력 시 기존 상품 정보 자동 연동
- ERP 번호, 발주일, 납품일, 입고 예정일 등 발주 정보 관리
- 스프레드시트 형태의 셀 단위 데이터 수정
- 입고 예정일 확정·미정 상태 관리 및 입고 완료 건 시각적 구분

6️⃣ 업로드 파일 및 이력 관리
- 업로드한 엑셀 파일 정보 및 업로드 이력 조회
- 업로드 파일 개별 삭제
- 국가별 또는 전체 업로드 파일 초기화
- 상품 마스터 정보를 유지한 상태에서 업로드 파일 별도 관리

7️⃣ 관리자 인증 및 접근 제어
- 관리자 접속 코드 기반 로그인
- 인증된 관리자에 한해 상품·재고·출고·발주 관리 기능 접근 허용
- 로그인 세션 유효시간 3시간 적용
- 인증 만료 시 자동 로그아웃 처리
<br><br><br>

## 🏗️ 시스템 아키텍처

```mermaid
flowchart LR
    user["👤 관리자<br/>(웹 브라우저)"]

    subgraph cicd["CI/CD"]
        direction TB
        gh["GitHub<br/>develop 브랜치"]
        actions["GitHub Actions<br/>이미지 빌드"]
        hub["Docker Hub<br/>backend · frontend 이미지"]
        gh -->|push| actions
        actions -->|push| hub
    end

    subgraph aws["AWS"]
        subgraph ec2["EC2 (Docker Compose)"]
            direction TB
            nginx["Nginx<br/>리버스 프록시"]
            fe["frontend 컨테이너<br/>React + Vite 정적 파일"]
            be["backend 컨테이너<br/>FastAPI + SQLAlchemy"]
            nginx -->|"/"| fe
            nginx -->|"/api"| be
        end
        s3[("S3<br/>업로드 엑셀 파일")]
        ssm["SSM<br/>Run Command"]
    end

    db[("PostgreSQL")]

    user -->|HTTP| nginx
    user -.->|"Presigned URL<br/>파일 직접 업로드"| s3
    be -->|"Presigned URL 발급 · 파일 조회"| s3
    be -->|SQL| db

    actions -->|배포 명령| ssm
    ssm -->|"git reset · compose pull · up"| ec2
    hub -.->|이미지 pull| ec2
```
<br><br><br>

## 🔗 ERD
- 실선은 외래키(FK)
- 점선은 FK 없이 `sku` 등 값으로 연결되는 논리적 관계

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







## 📁 디렉터리 구조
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

