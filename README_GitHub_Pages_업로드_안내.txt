# Brewing Science Academy v5 — GitHub Pages 업로드 안내

## 가장 중요한 업로드 규칙
압축을 푼 뒤 `Brewing_Science_Academy_v5` 폴더 자체를 업로드하지 마세요.
그 폴더를 열고, 그 안에 있는 파일들을 GitHub 저장소의 배포 루트에 직접 업로드해야 합니다.

정상적인 저장소 구조 예시:
- index.html
- sw.js
- supabase-config.js
- manifest.webmanifest
- icon.svg
- apple-touch-icon.png
- icon-192.png
- icon-512.png
- icon-512-maskable.png
- curriculum-index.json

잘못된 구조 예시:
- Brewing_Science_Academy_v5/index.html
- Brewing_Science_Academy_v5/sw.js

## 업로드 순서
1. GitHub 저장소 `beomjun0618/brewing-science-academy`를 엽니다.
2. 저장소 최상위 파일 목록에서 `index.html`이 바로 보여야 합니다.
3. ZIP을 PC에서 압축 해제합니다.
4. 압축 해제된 `Brewing_Science_Academy_v5` 폴더를 열어 내부 파일을 모두 선택합니다.
5. GitHub 저장소 최상위에서 Add file → Upload files를 선택합니다.
6. 선택한 파일들을 업로드하고 Commit changes를 누릅니다.
7. 기존 `supabase-config.js`에 본인의 프로젝트 URL과 publishable key가 들어 있다면, 업로드 파일의 설정과 비교해 기존 설정을 보존합니다. 비밀키/service_role 키는 절대 업로드하지 않습니다.
8. Settings → Pages에서 배포 Branch와 Folder가 현재 저장소 설정과 일치하는지 확인합니다. 일반적인 설정은 `main` / `/(root)`입니다.

## 적용 확인
- 저장소 최상위 `index.html`을 열어 파일 내용에 v4 개편 화면이 포함되어 있는지 확인합니다.
- Actions 탭에서 Pages 배포가 완료됐는지 확인합니다.
- 배포 완료 후 사이트를 강력 새로고침합니다.
- 이번 패키지의 `sw.js`는 문법 오류를 수정하고 캐시 이름을 v5로 변경했습니다.

주의: 이 패키지는 기존 HTML을 기반으로 한 화면 개편본입니다. 180개 강의의 전문 본문 전체가 완성된 것은 아닙니다.
