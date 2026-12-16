# AdaptSCM
### 국가별로 분산된 상품 코드를 통합하고 재고·출고·발주 데이터를 일원화하는 글로벌 상품 관리 시스템
> AdaptSCM은 국가별로 상이한 상품 코드를 통합하고, 재고·출고·발주·입고 데이터를 한곳에서 관리할 수 있는 통합 공급망 관리(SCM) 서비스입니다.

<br><br><br>

## 📌 프로젝트 개요
- 개발 기간 &nbsp; | &nbsp; 2026.03 ~ 2026.08
- 개발 인원 &nbsp; | &nbsp;1인 개인 프로젝트
- 담당 범위 &nbsp; | &nbsp; 요구사항 분석, DB 설계, 백엔드·프론트엔드 개발, 인프라 구축 및 배포
<br><br><br><br><br>

## 🛠️ 기술 스택
<table>
  <tr>
    <th>분류</th>
    <th>세부</th>
    <th>기술</th>
  </tr>
  <tr>
    <td rowspan="4" align="center"><b>Backend</b></td>
    <td>Language · Framework</td>
    <td>
      <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white">
      <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white">
    </td>
  </tr>
  <tr>
    <td>Database · ORM</td>
    <td>
      <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white">
      <img src="https://img.shields.io/badge/SQLAlchemy-D71F00?style=for-the-badge&logo=sqlalchemy&logoColor=white">
    </td>
  </tr>
  <tr>
    <td>Data Processing</td>
    <td>
      <img src="https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white">
      <img src="https://img.shields.io/badge/openpyxl-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white">
    </td>
  </tr>
  <tr>
    <td>Auth · Storage</td>
    <td>
      <img src="https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white">
      <img src="https://img.shields.io/badge/boto3-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white">
    </td>
  </tr>
  <tr>
    <td rowspan="2" align="center"><b>Frontend</b></td>
    <td>Framework · Build</td>
    <td>
      <img src="https://img.shields.io/badge/React_18-61DAFB?style=for-the-badge&logo=react&logoColor=black">
      <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white">
    </td>
  </tr>
  <tr>
    <td>Library</td>
    <td>
      <img src="https://img.shields.io/badge/Axios-5A29E4?style=for-the-badge&logo=axios&logoColor=white">
      <img src="https://img.shields.io/badge/ExcelJS-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white">
      <img src="https://img.shields.io/badge/SheetJS-2E7D32?style=for-the-badge&logo=microsoftexcel&logoColor=white">
      <img src="https://img.shields.io/badge/Lucide-F56565?style=for-the-badge&logo=lucide&logoColor=white">
    </td>
  </tr>
  <tr>
    <td rowspan="3" align="center"><b>Infra</b></td>
    <td>Cloud</td>
    <td>
      <img src="https://img.shields.io/badge/AWS_EC2-FF9900?style=for-the-badge&logo=amazonec2&logoColor=white">
      <img src="https://img.shields.io/badge/AWS_S3-569A31?style=for-the-badge&logo=amazons3&logoColor=white">
      <img src="https://img.shields.io/badge/AWS_SSM-DD344C?style=for-the-badge&logo=amazonaws&logoColor=white">
    </td>
  </tr>
  <tr>
    <td>Container · Server</td>
    <td>
      <img src="https://img.shields.io/badge/Docker_Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white">
      <img src="https://img.shields.io/badge/Docker_Hub-2496ED?style=for-the-badge&logo=docker&logoColor=white">
      <img src="https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white">
    </td>
  </tr>
  <tr>
    <td>CI/CD</td>
    <td>
      <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white">
    </td>
  </tr>
</table>

<br><br><br><br><br>

## ✨ 주요 기능
1️⃣ **상품 등록 및 국가별 SKU 통합 관리**
- 대표 상품을 기준으로 국가별 상품코드(SKU) 통합 관리
- 신규 상품 및 국가별 SKU 개별 등록 / 엑셀 일괄 등록 (템플릿 제공)
- 신규 상품 등록 시 기존 상품 정보와의 매핑 충돌 감지, 충돌 리포트 제공
- 재고·출고·발주 데이터 집계 전 미등록 상품코드 검증 및 집계 제외
- 지원 국가 : 한국·미국·대만·홍콩·일본·싱가포르/말레이시아·독일·영국·호주·아랍·동남아·태국 

2️⃣ **통합 상품 검색 및 상품 마스터 관리**
- 상품명 또는 국가별 상품코드 기반 통합 검색
- 동일 상품에 연결된 국가별 SKU 통합 조회 및 비교
- 브랜드, 상품명, 대표코드, 코드 버전, 마케팅 등급 등 상품 정보 조회 및 수정
- 사용자 정의 열 추가·삭제를 통한 상품 관리 항목 확장

3️⃣ **가용재고 조회 및 국가별 재고 비교**
- 국가별 대용량 재고 엑셀 파일 업로드
- 한국 및 해외 11개국의 가용재고 통합 관리
- 국가별·상품별·기준일별 가용재고 조회 및 집계
- 동일 기준일의 상품별 국가 간 가용재고 비교

4️⃣ **출고량 집계 및 판매처별 출고 추이 분석**
- 출고 내역 엑셀 업로드를 통한 출고량 집계
- 판매처별 집계 채널 자동 분류 (쿠팡, 올리브영, B2B, 해외몰 등)
- 미분류 판매처의 집계 채널 직접 지정
- 전체 출고량 및 월별·상품별·판매처별 출고 현황 조회
- 출고량 변화 추이 차트 시각화

5️⃣ **발주 및 입고 일정 관리**
- 발주 내역 개별 등록 및 엑셀 일괄 등록
- 상품코드 입력 시 기존 상품 정보와 발주 내역 자동 연동
- ERP 번호, 발주일, 납품일, 입고 예정일 등 발주 정보 관리
- 스프레드시트 형태의 셀 단위 데이터 수정
- 입고 예정일 확정 / 미정 / 및 입고 완료 등 상태 관리

6️⃣ **업로드 파일 및 이력 관리**
- 업로드한 엑셀 파일 정보 및 업로드 이력 조회
- 업로드 파일 개별 삭제
- 국가별 또는 전체 업로드 파일 초기화
- DB 상품 정보를 유지한 상태에서 업로드 파일만 별도 관리

7️⃣ **관리자 인증 및 접근 제어**
- 관리자 접속 코드 기반 로그인
- 인증된 관리자에 한해 상품·재고·출고·발주 관리 기능 접근 허용
- 로그인 세션 유효시간 3시간 적용
- 인증 만료 시 자동 로그아웃 처리
<br><br><br><br><br>

## 🏗️ 시스템 아키텍처
<img width="3000" height="2670" alt="image" src="https://github.com/user-attachments/assets/9bea8f2e-52ac-4eae-b5d5-7c5c53774dd6" />
<br><br><br><br><br>

## 🔗 ERD
<img width="7782" height="4464" alt="AdaptSCM-ERD drawio (1)" src="https://github.com/user-attachments/assets/afff95f0-ceb7-4f04-be0c-7200f2634d76" />
<br><br><br><br><br>


## 📁 디렉터리 구조
```
AdaptSCM/
├── .github/
│   └── workflows/              # GitHub Actions CI/CD
│
├── backend/                    # FastAPI 백엔드
│   ├── main.py                 # 애플리케이션 진입점
│   ├── domains/                # 도메인별 모듈
│   │   ├── auth/               # 인증 및 계정 관리
│   │   ├── item/               # 상품 마스터 및 SKU 매핑
│   │   ├── stock/              # 재고 업로드 및 집계
│   │   ├── shipment/           # 출고 집계 및 채널 관리
│   │   └── order/              # 발주 및 입고 관리
│   ├── shared/                 # 공통 모듈
│   │   ├── config/             # 환경변수 및 설정 관리
│   │   ├── db/                 # DB 연결 및 세션 관리
│   │   ├── storage/            # AWS S3 연동
│   │   └── sku.py              # SKU 정규화
│   └── Dockerfile
│
├── frontend/                   # React + Vite 프론트엔드
│   ├── src/                    # UI 및 API 연동
│   ├── public/                 # 정적 리소스
│   ├── src-tauri/              # Tauri 데스크톱 앱
│   ├── nginx.conf              # Nginx 설정
│   └── Dockerfile
│
├── docker-compose.yml          # 컨테이너 실행 환경 구성
└── requirements.txt            # Python 의존성 관리
```
