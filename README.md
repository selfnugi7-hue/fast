# 초록빛 한 주 – 안드로이드 앱 프로젝트

기존 웹앱(`www/`)을 Capacitor로 감싸 설치형 APK로 만드는 프로젝트입니다.

## 방법 A. GitHub에서 자동 빌드 (PC에 아무것도 설치 안 해도 됨)
1. GitHub에 새 저장소(repository)를 만들고, 이 폴더의 파일을 전부 올립니다. (`.github` 폴더 포함)
2. 저장소의 **Actions** 탭 → **Build Android APK** → **Run workflow** (push 하면 자동 실행됨)
3. 3~5분 뒤 실행 결과 맨 아래 **Artifacts**에서 `chorokbit-habit-apk`를 내려받아 압축 해제 → `app-debug.apk`
4. APK를 갤럭시로 옮겨 실행 → "출처를 알 수 없는 앱 설치"를 허용하면 설치됩니다.

## 방법 B. 내 PC에서 직접 빌드
필요: Node.js 20+, JDK 21, Android Studio(SDK 포함)
```
npm install
npx cap add android
npx capacitor-assets generate --android
npx cap sync android
cd android && ./gradlew assembleDebug
```
결과물: `android/app/build/outputs/apk/debug/app-debug.apk`

## 참고
- 웹 화면을 수정하려면 `www/index.html`을 고친 뒤 다시 빌드하세요.
- 기록은 앱 내부(localStorage)에 저장됩니다. 브라우저에 있던 기존 기록은 앱으로 자동 이전되지 않습니다.
- 구글 플레이 스토어에 올리려면 debug가 아닌 서명된 release 빌드(AAB)가 필요합니다.
