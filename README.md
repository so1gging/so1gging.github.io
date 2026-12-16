# 책장형 개인 기술 블로그

HTML, CSS, 바닐라 JavaScript로 만든 정적 블로그입니다. 빌드 도구 없이 동작하며, GitHub Pages 배포 워크플로가 루트 페이지와 자산을 `dist/`에 복사해 게시합니다.

## 구조

- `index.html`: GitHub Pages 사이트의 진입 페이지
- `assets/css/style.css`: 반응형 책장과 글 읽기 패널 스타일
- `assets/js/app.js`: 책 목록, 선택 상태, 게시글 표시와 첫 진입 애니메이션
- `assets/js/posts.js`: 예시 게시글 데이터와 30권의 책
- `preview/index.html`: 같은 자산을 불러오는 미리보기 페이지
- `.github/workflows/deploy-pages.yml`: `main`에 push되면 정적 파일을 배포
- `.nojekyll`: 정적 자산을 그대로 게시

## 글 추가 및 수정

`assets/js/posts.js`에서 `window.BLOG_POSTS` 항목을 수정하세요. 게시글 하나마다 책 한 권이 만들어집니다. 각 글의 `width`와 `height` 값을 조정해 책 크기를 바꿀 수 있습니다.

## 게시

저장소의 **Settings → Pages → Build and deployment**에서 Source가 **GitHub Actions**인지 확인하세요. 변경을 `main`에 병합하면 `Deploy GitHub Pages` 워크플로가 `index.html`, `.nojekyll`, `assets/`를 배포합니다. 완료된 주소는 저장소의 Pages 설정과 Actions 실행 결과에서 확인할 수 있습니다.

기존 React/Vite 소스는 저장소에 보존되어 있지만, 현재 Pages 배포는 위의 정적 책장 블로그를 게시하도록 구성되어 있습니다.
