# slide-engine

「슬라이드 뚝딱」으로 만든 수업 슬라이드(HTML)가 불러 쓰는 엔진입니다.
AI는 구조와 내용만 쓰고, 디자인·모션·발표 기능(전체 보기, 판서 펜, 퀴즈, 타이머 등)과 슬라이드 안에서 고치는 기능은 이 엔진이 맡습니다.

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/hirame-ki/slide-engine@v1.3.0/engine/slide-engine.css">
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/hirame-ki/slide-engine@v1.3.0/engine/themes/lab.css">
<script src="https://cdn.jsdelivr.net/gh/hirame-ki/slide-engine@v1.3.0/engine/slide-engine.js"></script>
```

- 디자인 56종(색 버전 226가지)이 `engine/themes/`에 있습니다. 한 종이 파일 하나이고, 색은 `data-tone`으로 고릅니다.
- 사용법과 버전 기록: [engine/README.md](engine/README.md)
- 예시: [samples/showcase.html](samples/showcase.html) (디자인마다 9장, `?t=lab`), [samples/reference-deck.html](samples/reference-deck.html) (임시 주제 「물의 순환」)
- 한 번 만든 버전 태그의 파일은 바꾸지 않습니다. 이미 만들어진 슬라이드가 그 주소를 쓰기 때문입니다.

라이선스: MIT
