# Kmong × 한국기술 HUB

크몽·한국기술 HUB 협업으로 진행된 콘텐츠 및 관리자 화면 중심의 React 웹 프론트엔드 프로젝트입니다.

## 주요 기능

- 게시판과 뉴스·이벤트·지원 콘텐츠 관리 화면
- 기술 및 콘텐츠 문의 목록·상세 화면
- 회원 및 운영자 관리, 마이페이지
- 배너·팝업 관리 및 메일/뉴스 작성 화면
- 버튼, 표, 모달, 검색, 날짜 선택기 등 공통 UI

## 기술 스택

- React 18 · Next.js 14 (Pages Router)
- JavaScript · TypeScript · Sass
- TinyMCE · React Datepicker

## 프로젝트 구조

| 경로 | 역할 |
| --- | --- |
| `src/pages/` | 서비스 및 관리 페이지 |
| `src/components/` | 공통 UI·레이아웃 |
| `src/containers/` | 페이지별 화면 컨테이너 |
| `public/` | 정적 리소스 |

## 개발 환경 및 실행

```bash
npm ci
npm run dev
```

브라우저에서 `http://localhost:3000`에 접속합니다.

```bash
npm run build
npm run start
```

## 참고

기존 Create React App 템플릿 대신 현재 `package.json`에 정의된 Next.js 개발·빌드 스크립트를 사용합니다. 서버 API 및 운영 배포 환경은 별도 확인이 필요합니다.
