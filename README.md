# 💍 모바일 웨딩 청첩장

> 국비지원 교육과정 세미 프로젝트 | 6인 팀 프로젝트 | 2025

## 프로젝트 개요

모바일 환경에 최적화된 웨딩 청첩장 웹 애플리케이션입니다.  
실제 청첩장처럼 슬라이드 사진 배너, 예식 정보, 지도 연동 등의 기능을 구현하였습니다.

---

## 🛠 기술 스택

| 구분 | 기술 |
|------|------|
| Frontend | React, JavaScript (ES6+) |
| 빌드 도구 | Vite |
| 스타일 | CSS |

---

## 👤 담당 기능: SlideBanner 컴포넌트

### 역할

웨딩 청첩장의 핵심 시각 요소인 **슬라이드 배너**를 단독 개발하였습니다.

### 구현 내용

- **자동 슬라이드** — 일정 간격으로 이미지를 자동 전환하는 타이머 로직 구현 (`setInterval` 기반)
- **수동 제어** — 좌/우 화살표 버튼 클릭으로 슬라이드를 직접 이동 가능
- **인디케이터(Dot)** — 현재 슬라이드 위치를 시각적으로 표시하고, 클릭 시 해당 슬라이드로 이동
- **무한 루프** — 마지막 슬라이드에서 첫 번째로 자연스럽게 연결되는 순환 구조 구현
- **CSS 트랜지션** — `transition` 속성을 활용한 부드러운 슬라이드 애니메이션 적용

### 구현 포인트

자동 슬라이드 실행 중 사용자가 수동 조작 시 타이머를 초기화하여 **UX 충돌을 방지**하였습니다.  
컴포넌트 언마운트 시 `clearInterval`로 메모리 누수를 방지하는 클린업 처리를 적용하였습니다.

```jsx
// 컴포넌트 언마운트 시 타이머 정리
useEffect(() => {
  const timer = setInterval(() => {
    setCurrentIndex(prev => (prev + 1) % images.length);
  }, 3000);

  return () => clearInterval(timer); // cleanup
}, [currentIndex]);
```

---

## 📂 프로젝트 구조

```
src/
├── components/
│   ├── SlideBanner/       # 슬라이드 배너 (담당)
│   │   ├── SlideBanner.jsx
│   │   └── SlideBanner.css
│   └── ...
├── App.jsx
└── main.jsx
```

---

## 🚀 실행 방법

```bash
# 의존성 설치
npm install

# 개발 서버 실행
npm run dev

# 빌드
npm run build
```

---

## 👥 팀 구성

| 이름 | 역할 |
|------|------|
| 정병민 (본인) | SlideBanner 컴포넌트 개발 |
| 팀원 5명 | 각 섹션별 분담 개발 |

---

## 📎 관련 링크

- [Nailed 프로젝트 (팀 최종 프로젝트)](https://github.com/byeongminjeong49-ui/nailed_BE)
- [포트폴리오](https://github.com/byeongminjeong49)
