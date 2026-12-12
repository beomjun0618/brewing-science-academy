# Brewing Science Academy — GitHub Pages 배포 파일

## 배포 방법
1. GitHub에 로그인하고 `New repository`를 누릅니다.
2. 저장소 이름을 `brewing-science-academy`처럼 정합니다.
3. 처음 배포는 **Public** 저장소를 권장합니다. 이 저장소의 HTML/JS 소스는 공개됩니다. 개인 정보, 비밀번호, API 키를 올리지 마세요.
4. `Add file` → `Upload files`를 누르고 이 폴더 안의 모든 파일을 업로드합니다. `index.html`은 저장소 최상위(root)에 있어야 합니다.
5. `Commit changes`를 누릅니다.
6. 저장소의 `Settings` → `Pages`로 이동합니다.
7. `Build and deployment`에서 `Deploy from a branch`를 선택합니다.
8. Branch를 `main`, Folder를 `/(root)`로 선택하고 `Save`를 누릅니다.
9. 배포가 완료되면 Pages 화면에 `https://깃허브아이디.github.io/저장소이름/` 주소가 표시됩니다.

## iPhone에서 설치
1. iPhone Safari에서 위 HTTPS 주소를 엽니다.
2. 공유 버튼(네모에서 위쪽 화살표)을 누릅니다.
3. `홈 화면에 추가`를 선택합니다.
4. 추가된 아이콘으로 실행합니다.

## 데이터와 개인정보
- 학습 기록은 현재 브라우저의 `localStorage`에 저장됩니다. 이 패키지는 서버 계정이나 클라우드 동기화를 제공하지 않습니다.
- PC와 iPhone은 별도 저장 공간을 사용하므로 학습 기록이 자동으로 서로 동기화되지 않습니다.
- 브라우저 데이터 삭제, 기기 변경, 사이트 주소 변경 시 기록이 사라질 수 있으니 앱 안의 백업/내보내기 기능을 주기적으로 사용하세요.
- GitHub Pages 저장소가 Public이면 소스 코드는 누구나 볼 수 있습니다. 학습자의 로컬 기록은 서버로 전송하지 않지만, 공개 저장소에 개인 정보나 비밀키를 올리면 안 됩니다.
- 서비스 워커를 통해 앱 기본 파일을 캐시하여 재방문 시 오프라인 실행을 지원하도록 구성했습니다. 최초 접속과 최초 캐시 완료에는 인터넷 연결이 필요합니다.

## 주의
GitHub Pages는 정적 웹 호스팅입니다. 실제 공개 주소는 사용자의 GitHub 저장소에 파일을 업로드하고 Pages 배포를 활성화해야 생성됩니다. 이 패키지만으로 공개 URL이 자동 생성되지는 않습니다.
