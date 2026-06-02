# AI Shopping Rehab Game - Airbnb Style

뇌졸중 환자의 인지기능, 시각탐색, 실행기능, 기억력 훈련을 위한 JavaScript 기반 웹 재활게임입니다.

## 이번 버전 특징

- Airbnb 스타일 기반의 흰 배경, 부드러운 카드, 둥근 버튼 UI
- Rausch 색상 `#ff385c`를 주요 CTA 색상으로 사용
- 검색바 형태의 시작 화면
- 손동작 인식 기능 제외
- 클릭 기반 물건 선택
- 드래그 앤 드롭 정리 과제
- localStorage 회기 기록 저장
- 이전 회기 결과 기반 자동 난이도 적용

## 실행 방법

```bash
python -m http.server 5500
```

브라우저에서 접속:

```txt
http://localhost:5500
```

## Vercel 배포 설정

- Framework Preset: Other
- Build Command: 비우기
- Output Directory: `.` 또는 비우기

## 파일 구성

```txt
index.html
style.css
app.js
data.js
aiDifficulty.js
report.js
README.md
```

## 주의

본 게임은 재활훈련 보조 도구이며, 의학적 진단 또는 표준화 평가를 대체하지 않습니다.
