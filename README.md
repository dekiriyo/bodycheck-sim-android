# 바디체크 — Android APK

「바디체크 — 1년 뒤 나의 두 얼굴」(걸음 수 하나로 보는 신체 관리 3D 시뮬레이터 시제품) 웹앱을 Capacitor로 감싼 안드로이드 앱 저장소입니다.

- 앱 이름: **바디체크**
- 패키지 ID: `com.dekiriyo.bodycheck`
- 웹 자산: `bodycheck-pwa.zip` → 빌드 시 `www/`로 풀림
- 웹 버전: https://bodycheck-sim.pages.dev/

## APK 다운로드·설치 방법 (갤럭시 폰)

1. 이 저장소의 **Actions** 탭에서 **Build Android APK** 워크플로의 성공한 실행(녹색 체크)을 엽니다.
2. 페이지 아래 **Artifacts**에서 `bodycheck-debug-apk`를 눌러 내려받습니다. (zip 안에 `bodycheck-debug.apk`)
3. 폰에서 zip을 풀고 `bodycheck-debug.apk`를 탭합니다.
4. 처음 설치라면 "출처를 알 수 없는 앱 설치"를 허용한 뒤 설치합니다.

## 다시 빌드하기

- **Actions** 탭 → **Build Android APK** → **Run workflow** (또는 `main` 브랜치에 push하면 자동 실행)

## 빌드 구성

- `bodycheck-pwa.zip` — 웹 앱(PWA) 정적 파일 23개 (index.html, manifest.json, sw.js, 아이콘 4, 3D 캐릭터 16)
- `capacitor.config.json` — Capacitor 설정 (appId `com.dekiriyo.bodycheck`, appName `바디체크`, webDir `www`)
- `package.json` — Capacitor 6 (core / cli / android)
- `.github/workflows/build-apk.yml` — Ubuntu 러너에서 `npm install` → `npx cap add android` → `npx cap sync android` → `./gradlew assembleDebug` → APK 아티팩트 업로드

## 안내

- 디버그(debug) 시제품 빌드입니다. 체형 변화는 시각 미리보기이며 실제 의료 예측이 아닙니다.
- 체험용 시제품이며 로그인·결제는 데모 흐름으로 동작합니다.
