# THE GRID — Privacy Policy Site

THE GRID iOS 앱의 개인정보처리방침을 호스팅하는 정적 사이트입니다. 한국어/영어 탭 전환 지원.

## 배포 방법 (GitHub Pages, 무료·5분)

### 1. GitHub에 새 repo 생성
- https://github.com/new
- Repository name: `thegrid-privacy` (권장)
- Public 선택
- "Add a README" 체크는 **해제** (이미 있음)
- **Create repository**

### 2. 로컬에서 push
```bash
cd /Users/jhclaw/Documents/dev/theGrid/thegrid-privacy
git init
git add .
git commit -m "chore: initial privacy policy site"
git branch -M main
git remote add origin https://github.com/<YOUR_USERNAME>/thegrid-privacy.git
git push -u origin main
```

### 3. GitHub Pages 활성화
- repo → **Settings** → 좌측 **Pages**
- Source: **Deploy from a branch**
- Branch: **main** / **/(root)**
- **Save**
- 1~2분 기다리면 최상단에 URL 표시:
  ```
  https://<YOUR_USERNAME>.github.io/thegrid-privacy/
  ```

### 4. App Store Connect에 등록
이 URL을 아래 두 곳에 입력:
- App Store Connect → **App Information** → **Privacy Policy URL**
- 앱 내 설정 화면 (선택 사항, 링크 걸어두면 신뢰도 ↑)

## 업데이트
방침 내용 바꾸고 싶을 땐 `index.html` 수정 → `git push` → 자동 재배포 (Jekyll 아님, 순수 HTML이라 즉시 반영).
