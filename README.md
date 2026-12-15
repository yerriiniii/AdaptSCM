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





