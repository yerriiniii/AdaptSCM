# AdaptSCM

해외·국내 채널별 **재고 · 출고 · 발주/입고 · 상품마스터**를 한곳에서 관리하는 SCM(공급망 관리) 웹 서비스입니다.
엑셀 업로드로 데이터를 집계해 국가·일자별 뷰를 제공하며, 웹(Docker)과 Windows 데스크톱(Tauri) 두 형태로 배포합니다.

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

## 프로젝트 구조

```
AdaptSCM/
├── backend/
│   ├── main.py                 # FastAPI 엔트리포인트 (/health 포함)
│   ├── domains/                # 도메인별 models / routers / schemas / services
│   │   ├── auth/               # 인증 · JWT · 관리자 부트스트랩
│   │   ├── stock/              # 재고 집계 · 업로드 파일
│   │   ├── shipment/           # 출고 집계 · 매트릭스 · 채널 매핑
│   │   ├── order/              # 발주 · 입고
│   │   └── item/               # SKU 매핑 · 상품마스터
│   ├── shared/                 # 설정, DB 세션, S3 클라이언트, SKU 유틸
│   └── Dockerfile
├── frontend/
│   ├── src/                    # React 앱 (App, AuthGate, ItemMasterTab 등)
│   ├── src-tauri/              # Tauri 데스크톱 설정
│   ├── nginx.conf
│   └── Dockerfile
├── .github/workflows/docker.yml  # CI/CD
├── docker-compose.yml
├── requirements.txt
├── WEB_RUN.md                  # 웹 실행 · 배포 상세 가이드
└── DESKTOP_RUN.md              # 데스크톱(Tauri) 빌드 가이드
```

## 시작하기

### 1. 환경변수

프로젝트 루트에 `.env` 파일을 만들고 아래 값을 설정합니다. (`.env`는 커밋하지 않습니다.)

| 변수 | 설명 |
| --- | --- |
| `DATABASE_URL` | PostgreSQL 접속 URL |
| `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_REGION` | AWS 자격 증명 |
| `S3_BUCKET`, `S3_PREFIX` | 업로드 파일 저장 버킷 / 경로 |
| `JWT_SECRET` | JWT 서명 키 (운영에서는 긴 무작위 문자열) |
| `JWT_EXPIRE_MINUTES` | 토큰 만료 시간 (기본 180분) |
| `ADMIN_ACCESS_CODE` | 관리자 진입용 인증번호 (필수) |
| `INITIAL_ADMIN_EMAIL`, `INITIAL_ADMIN_PASSWORD` | 최초 1회 생성할 관리자 계정 |
| `FRONTEND_ORIGINS` | CORS 허용 출처 (쉼표 구분) |
| `VITE_DEV_PROXY_API` | 개발 시 Vite가 `/api`를 넘길 백엔드 주소 |
| `PUBLIC_APP_URL` | 서비스 공개 URL |
| `EMAIL_SMTP_*` | 메일 발송용 SMTP 설정 |

### 2. 로컬 실행

**Backend**

```bash
pip install -r requirements.txt
cd backend
python -m uvicorn main:app --reload --port 8000
# 확인: http://localhost:8000/health
```

**Frontend**

```bash
cd frontend
npm install
npm run dev
# 접속: http://localhost:5173
```

로컬 DB가 필요하면 Docker로 PostgreSQL만 띄울 수 있습니다.

```bash
docker compose --profile local up -d database
```

### 3. Docker Compose 실행

```bash
docker compose up -d
```

| 서비스 | 포트 |
| --- | --- |
| frontend (Nginx) | `3000` |
| backend (FastAPI) | `8000` |
| database (`local` 프로필) | `5432` |

### 4. 데스크톱 앱 (Tauri)

```bash
cd frontend
npm run tauri:dev     # 개발 실행
npm run tauri:build   # 설치 파일 빌드 (.exe / .msi)
```

자세한 내용은 [DESKTOP_RUN.md](./DESKTOP_RUN.md)를 참고하세요.

## API 개요

인증은 `/api/auth`, 나머지 기능은 `/api/adaptscm` 접두사를 씁니다. 서버 실행 후 `http://localhost:8000/docs`에서 전체 명세(Swagger)를 볼 수 있습니다.

| 경로 | 설명 |
| --- | --- |
| `POST /api/auth/access-code` · `POST /api/auth/extend` · `GET /api/auth/me` | 로그인 · 세션 연장 · 내 정보 |
| `GET /view` · `POST /aggregate` | 재고 집계 뷰 조회 · 엑셀 집계 |
| `POST /upload-url` · `POST /complete-upload` · `/files` | S3 직접 업로드 · 업로드 파일 관리 |
| `/shipment/aggregate` · `/shipment/view` | 출고 집계 · 조회 |
| `/purchase-orders` | 발주 CRUD · import · 입고 라인 |
| `/mappings` · `/mappings/master-rows` · `/sku-hint` | SKU 매핑 · 상품마스터 · SKU 힌트 |
| `GET /health` | 서버 · DB · S3 상태 확인 |

## 배포 (CI/CD)

`develop` 브랜치에 push하면 GitHub Actions가 자동으로 배포합니다.

1. 백엔드 · 프론트엔드 Docker 이미지를 빌드해 커밋 SHA 태그로 Docker Hub에 push
2. AWS SSM으로 EC2에 접속해 저장소를 `origin/develop`과 동기화
3. `.env`의 `IMAGE_TAG`를 갱신한 뒤 `docker compose pull && up -d`

수동 배포 · Nginx 설정 예시는 [WEB_RUN.md](./WEB_RUN.md)를 참고하세요.

## 커밋 컨벤션

```
[Feat]    새 기능
[Fix]     버그 수정
[Design]  UI / 스타일 변경
[Chore]   빌드 · 배포 · 설정
[Docs]    문서
```
