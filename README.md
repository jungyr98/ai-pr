# AI 활용 실무 교육 - 모바일 랜딩 페이지

AI 활용이 막막한 직장인들을 위한 실무 기반 교육 프로그램의 모바일 랜딩 페이지입니다.

## 📱 프로젝트 개요

이 프로젝트는 다음을 제공합니다:
- **AI 워크 스마트**: 실전 AI 활용법 & 성공 사례
- **AI 동료 만들기**: No-code/Low-code 업무 자동화
- **AI로 데이터 인사이트 발견**: 데이터 분석 & 시각화

사용자는 커피챗을 통해 직접 상담을 받을 수 있습니다.

## 🎨 디자인 특징

### 색상 테마
- **Primary Color**: #4A90E2 (신뢰감 있는 블루)
- **Secondary Color**: #F8FAFB (밝은 배경)
- **Accent Color**: #2E7BD4 (강조 색상)

### 주요 요소
- 밝고 현대적인 UI/UX
- 모바일 우선 반응형 디자인
- 부드러운 애니메이션 효과
- 접근성 최적화 (WCAG 준수)

## 📁 프로젝트 구조

```
.
├── index.html           # 메인 HTML 파일
├── css/
│   └── style.css       # 스타일시트 (모바일 반응형)
├── js/
│   └── main.js         # JavaScript 로직
└── README.md           # 이 파일
```

## 🚀 빠른 시작

### 설치
저장소를 클론하거나 파일을 다운로드합니다.

```bash
git clone <repository-url>
cd ai-pr
```

### 실행
브라우저에서 `index.html` 파일을 직접 열기만 하면 됩니다.

```bash
# Windows
start index.html

# macOS
open index.html

# Linux
xdg-open index.html
```

또는 간단히 파일 탐색기에서 `index.html`을 더블클릭하세요.

## 📄 페이지 구조

### 1. Hero Section
- 임팩트 있는 메인 제목
- 핵심 메시지 전달
- 스크롤 유도 화살표 아이콘

### 2. About Section
3가지 주요 혜택:
- 📈 생산성 극대화
- 🎨 창의성 발휘
- ⚡ 실무 적용

### 3. Content Section
3개의 학습 주제 카드:
- 💡 AI 워크 스마트
- 🤖 AI 동료 만들기
- 📊 AI로 데이터 인사이트 발견

각 카드는 호버 시 상승 애니메이션과 함께 추가 정보를 표시합니다.

### 4. CTA Section
- 커피챗 예약 버튼
- 구글 폼으로 직접 연결: https://forms.gle/J95eGKBAYdnpVycq6
- 새 탭에서 열기

### 5. Footer
저작권 정보

## 🎬 주요 기능

### 스크롤 애니메이션
- **Intersection Observer API** 활용
- 뷰포트에 진입할 때 자동으로 카드 애니메이션 시작
- 부드러운 페이드인 효과

### 인터랙티브 요소
- **카드 호버 효과**: 마우스 오버 시 위로 상승
- **버튼 애니메이션**: 클릭 시 피드백
- **스크롤 인디케이터**: 아래로 스크롤 유도

### 반응형 디자인
- **Mobile**: 320px 이상 (기본)
- **Tablet**: 600px 이상
- **Desktop**: 769px 이상
- 모든 화면 크기에서 최적화된 표시

### 접근성
- Semantic HTML5 구조
- 키보드 네비게이션 지원
- 명확한 포커스 상태
- Alt 텍스트 및 ARIA 레이블

## 💻 기술 스택

- **HTML5**: 시맨틱 마크업
- **CSS3**: 모바일 반응형 + 애니메이션
- **Vanilla JavaScript**: 순수 JavaScript (외부 라이브러리 없음)

### 성능 특징
- 최소한의 의존성 (외부 라이브러리 불필요)
- 빠른 로딩 속도
- SEO 최적화
- 성능 모니터링 (콘솔 로그)

## 🎨 CSS 특징

### Variables 활용
```css
:root {
    --primary-color: #4A90E2;
    --primary-dark: #2E7BD4;
    --primary-light: #E8F1FF;
    --secondary-color: #F8FAFB;
    /* ... 추가 변수 */
}
```

### 애니메이션
- `fadeInDown`: 상단에서 페이드인
- `fadeInUp`: 하단에서 페이드인
- `bounce`: 탄성 애니메이션
- `scaleIn`: 확대 애니메이션
- `bounceIn`: 탄성 확대 애니메이션

### Media Queries
반응형 디자인을 위한 다양한 브레이크포인트:
- 480px (모바일)
- 600px (모바일+)
- 769px (데스크톱)

## 🔧 JavaScript 기능

### Scroll Animation
```javascript
// Intersection Observer로 스크롤 애니메이션 감지
const observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
        if (entry.isIntersecting) {
            entry.target.classList.add('visible');
        }
    });
}, observerOptions);
```

### Smooth Scroll
- 앵커 링크 클릭 시 부드러운 스크롤
- 스크롤 인디케이터 클릭 시 About 섹션으로 이동

### 키보드 네비게이션
- Tab 키로 포커스 이동
- Enter 키로 버튼 활성화

## 📖 사용법

### 커피챗 버튼 사용
1. "☕ 커피챗 예약하기" 버튼 클릭
2. 새 탭에서 구글 폼 열기
3. 이름, 연락처, 문의 내용 입력
4. 제출

### 모바일에서 보기
- 브라우저에서 페이지 열기
- 개발자 도구(F12) → 반응형 디자인 모드 활성화
- 다양한 기기 크기로 테스트

## 🔄 커스터마이징

### URL 변경
`index.html` 파일에서 다음 줄을 수정:

```html
<a href="https://forms.gle/J95eGKBAYdnpVycq6" target="_blank" class="cta-button" id="coffeeChat">
```

### 색상 변경
`css/style.css`의 CSS Variables 수정:

```css
:root {
    --primary-color: #YOUR_COLOR;
    --primary-dark: #YOUR_DARK_COLOR;
    /* ... 다른 색상 */
}
```

### 콘텐츠 변경
`index.html`에서 각 섹션의 텍스트 직접 수정

## 📱 브라우저 호환성

- Chrome (최신)
- Firefox (최신)
- Safari (최신)
- Edge (최신)
- 모바일 브라우저 (iOS Safari, Chrome Mobile 등)

## ✅ 체크리스트

- [x] Hero 섹션 구현
- [x] About 섹션 구현
- [x] Content 섹션 (3개 카드) 구현
- [x] CTA 섹션 구현
- [x] Footer 구현
- [x] 모바일 반응형 디자인
- [x] 스크롤 애니메이션
- [x] 호버 효과
- [x] 커피챗 링크 연결
- [x] 접근성 최적화
- [x] 성능 최적화

## 📞 연락처

커피챗: https://forms.gle/J95eGKBAYdnpVycq6

## 📄 라이선스

© 2024 AI 활용 실무 교육. 모든 권리 보유.

## 🎯 향후 계획

- [ ] 다크 모드 지원
- [ ] 다국어 지원 (영어, 중국어 등)
- [ ] 추천사/후기 섹션 추가
- [ ] FAQ 섹션 추가
- [ ] 간단한 문의 폼 추가
- [ ] 애널리틱스 통합
- [ ] SEO 메타 태그 강화
- [ ] 이메일 뉴스레터 구독 기능

## 📝 변경 사항

### v1.0.0 (2024-02-22)
- 초기 출시
- 모든 주요 섹션 구현
- 모바일 반응형 디자인 완성
- 커피챗 구글 폼 연결

---

**마지막 업데이트**: 2024년 2월 22일

이 프로젝트에 대해 궁금한 점이 있으신가요? 커피챗으로 직접 상담받으세요! ☕
