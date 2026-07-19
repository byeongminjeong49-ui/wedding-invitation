# 모바일 웨딩 청첩장

웨딩 청첩장 제작·판매 웹 서비스입니다. 국비지원 교육과정에서 진행한 6인 세미 프로젝트이고,
저는 메인 화면의 슬라이드 배너(SlideBanner) 컴포넌트를 맡아서 개발했습니다.

- 개발 기간: 2025년
- 팀 구성: 6인, 컴포넌트 단위로 분담
- 담당 코드: [`src/components/SlideBanner`](./src/components/SlideBanner)

<!-- 스크린샷/GIF 추가 예정 -->

## 기술 스택

React / Vite / JavaScript(ES6+) / CSS3

슬라이드 배너는 Swiper 같은 라이브러리를 쓰지 않고 React Hooks만으로 직접 구현했습니다.
라이브러리를 쓰면 금방 끝나는 기능이지만, 타이머 관리나 컴포넌트 생명주기를
제대로 이해하고 싶어서 일부러 직접 만들었습니다.

## 담당 기능: SlideBanner

메인 화면 상단에서 청첩장 디자인 카테고리(Classic, Modern, Natural, Romantic)를
2초 간격으로 자동 순환하며 보여주는 배너입니다.

구현한 것들:

- 자동 슬라이드 전환. 마지막 슬라이드에서 첫 번째로 돌아가는 무한 순환 구조
- 마우스를 올리면 전환이 멈추고, 벗어나면 다시 재생
- 인디케이터(dot) 클릭으로 원하는 슬라이드로 바로 이동
- 슬라이드마다 상품목록/이벤트 페이지로 가는 버튼 2개
- 비활성 슬라이드에 aria-hidden 처리

hover 시 정지 기능을 넣은 이유는, 버튼을 누르려는 순간 슬라이드가 넘어가버리면
사용자 입장에서 상당히 불편할 것 같았기 때문입니다.

### 타이머를 useRef로 관리한 이유

setInterval의 ID를 state가 아니라 useRef에 저장했습니다.

```jsx
const intervalRef = useRef(null);

const startAuto = () => {
  if (intervalRef.current) return; // 타이머가 이미 있으면 새로 만들지 않음
  intervalRef.current = setInterval(() => {
    setActiveIndex((prev) => (prev + 1) % banners.length);
  }, 2000);
};

const stopAuto = () => {
  clearInterval(intervalRef.current);
  intervalRef.current = null;
};
```

처음에는 타이머 ID를 어디에 둬야 할지 고민했는데, 화면에 표시할 값이 아니니까
state에 두면 불필요한 리렌더링만 생깁니다. ref에 두면 렌더링과 무관하게 값이 유지되고,
startAuto 첫 줄의 가드 덕분에 리렌더링 때마다 타이머가 중복 생성되는 것도 막을 수 있었습니다.

### 개발하면서 겪은 문제들

**1. hover 정지/재생을 반복하면 전환 간격이 불규칙해지는 문제**

isPaused라는 state를 만들고 useEffect 의존성에 연결해서 해결했습니다.
일시정지 상태가 바뀔 때마다 클린업 함수가 기존 타이머를 먼저 정리한 뒤
새 타이머를 시작하기 때문에, 어느 타이밍에 hover해도 타이머는 항상 하나만 돕니다.

```jsx
useEffect(() => {
  if (isPaused) return;
  startAuto();
  return () => stopAuto(); // 클린업: 상태 변경, 언마운트 시 타이머 정리
}, [isPaused]);
```

**2. 페이지를 이동해도 타이머가 살아있는 문제**

언마운트된 컴포넌트에 상태 업데이트를 시도한다는 경고가 떴습니다.
수업에서 배웠던 클린업 함수(useEffect가 리턴하는 함수) 개념을 여기에 적용해서,
언마운트 시 clearInterval이 실행되도록 처리했습니다. 배운 내용을 실제 컴포넌트에
적용해본 첫 사례라 기억에 남습니다.

**3. dot 클릭 후 포커스 테두리가 남는 문제**

클릭 핸들러에서 e.currentTarget.blur()를 호출해 포커스를 바로 해제했습니다.

### 배운 점

state와 ref의 선택 기준이 명확해졌습니다. 화면에 보여야 하는 값은 state,
값만 유지하면 되는 건 ref. 그리고 클린업 함수가 왜 필요한지 경고 메시지를
직접 만나보고 나서야 체감했습니다. 여기서 다진 React 기초로 이후 팀 최종
프로젝트(Nailed)에서는 프론트엔드 전반을 맡을 수 있었습니다.

## 프로젝트 구조

```
src/
├── components/
│   ├── SlideBanner/        # 담당 파트
│   │   ├── SlideBanner.jsx
│   │   └── SlideBanner.css
│   └── ...
├── App.jsx
└── main.jsx
```

## 실행 방법

```bash
npm install
npm run dev
```

## 관련 프로젝트

[Nailed](https://github.com/byeongminjeong49-ui/nailed_BE) - 팀 최종 프로젝트.
Spring Boot 기반 중고거래 플랫폼에서 인증/인가, 마이페이지를 담당했습니다.
