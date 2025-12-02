# DualCrypt Certificate Authority (CA)

공개키 기반 전자인증서 발급 및 검증 시스템

## 프로젝트 소개

DualCrypt CA는 공개키 암호화 기술을 기반으로 한 전자인증서 발급 및 검증 서비스입니다. 안전한 디지털 신원 확인을 위해 최신 암호화 알고리즘을 적용하고 있습니다.

## 주요 기능

- 🔐 **전자인증서 발급**: 공개키를 업로드하여 CA가 서명한 인증서 발급
- ✅ **인증서 검증**: 발급된 인증서의 유효성 검증
- 📋 **CA 루트 인증서 정보 조회**: CA의 루트 인증서 정보 확인
- 📥 **인증서 다운로드**: 발급된 인증서 및 CA 공개키 다운로드

## 기술 스택

- **Frontend**: Next.js 16, React 19, TypeScript
- **Styling**: Tailwind CSS 4
- **암호화**: Node.js Crypto (SHA-256, RSA)

## 시작하기

### 설치

```bash
npm install
```

### 개발 서버 실행

```bash
npm run dev
```

브라우저에서 [http://localhost:3000](http://localhost:3000)을 열어 확인하세요.

### 빌드

```bash
npm run build
npm start
```

## 보안 정책

- 모든 인증서는 SHA-256 해시 알고리즘으로 보호됩니다
- CA 개인키는 `/ca/` 디렉토리에 보관되며 Git에서 제외됩니다
- 24시간 365일 무중단 서비스

## 라이선스

© 2025 DualCrypt Certificate Authority. All rights reserved.

