# SwingLab 앱 (iPhone · Android)

웹앱 SwingLab을 [Capacitor](https://capacitorjs.com)로 감싸서 App Store와 Google Play에 올릴 앱으로 만드는 프로젝트예요.
서비스 중인 웹앱(`gh-pages` 브랜치)과는 따로 있는 브랜치라, 여기서 무엇을 바꿔도 지금 사이트에는 영향이 없어요.

## 들어 있는 것

| 폴더·파일 | 내용 |
| --- | --- |
| `www/` | 앱 화면. 지금 사이트의 SwingLab v78(자동 촬영·임팩트 소리)에 `login-test`의 로그인(아이디 로그인, 이메일 인증, 미결제 잠금)을 합친 버전이에요 |
| `ios/` | iPhone 앱 Xcode 프로젝트 (Swift Package Manager 사용, CocoaPods 필요 없음) |
| `android/` | Android 앱 Android Studio 프로젝트 |
| `capacitor.config.json` | 앱 이름 `SwingLab`, 앱 ID `com.kinggun9090.swinglab` |

카메라·마이크·사진 저장 권한 안내 문구는 이미 넣어 두었어요.

## Mac에서 처음 한 번 준비하기

1. **Node.js 24 이상** 설치 (Capacitor 9가 요구해요)
2. **Xcode** 설치 (App Store에서 무료) → iPhone 앱
3. **Android Studio** 설치 (무료) → Android 앱
4. 이 브랜치를 내려받고 패키지 설치

```bash
git clone -b app https://github.com/kinggun9090/kinggun9090 swinglab-app
cd swinglab-app
npm install
```

## 폰에서 돌려 보기

```bash
npm run ios       # Xcode가 열려요. 위쪽에서 내 iPhone을 고르고 ▶ 버튼
npm run android   # Android Studio가 열려요. 연결한 폰을 고르고 ▶ 버튼
```

- iPhone에 설치하려면 Xcode의 Signing & Capabilities에서 내 Apple 계정을 Team으로 골라야 해요. 무료 Apple 계정으로도 내 폰에서 7일 동안은 시험해 볼 수 있어요.
- Android 폰은 개발자 옵션에서 USB 디버깅을 켜고 연결하면 돼요.

## 맥 없이 클라우드에서 iPhone 앱 만들기 (GitHub Actions → TestFlight)

`app` 브랜치에 커밋이 올라가면 `.github/workflows/ios-testflight.yml`이 GitHub의 Mac 서버에서 앱을 만들어요.
이 저장소는 공개라서 Mac 서버 사용료가 없어요.

- 저장소 **Settings > Secrets and variables > Actions**에 `APPLE_TEAM_ID`, `ASC_KEY_ID`, `ASC_ISSUER_ID`, `ASC_KEY_P8` 4개를 넣으면
  서명까지 해서 App Store Connect(TestFlight)에 올려요. 인증서·프로비저닝 프로필은 API 키로 자동으로 만들어져요.
- 4개가 없으면 서명 없이 빌드만 해 보고 끝나요.
- 다시 돌리고 싶으면 **Actions** 탭에서 지난 실행을 열고 **Re-run all jobs**를 누르면 돼요.
- 빌드 번호는 실행할 때마다 자동으로 올라가요. 버전(1.0)은 Xcode 프로젝트의 `MARKETING_VERSION`이에요.

## 화면(`www/index.html`)을 바꾼 뒤

```bash
npx cap sync
```

를 실행하면 바뀐 화면이 iPhone·Android 프로젝트에 복사돼요.

## 아직 남은 일

- [ ] 앱 아이콘과 시작 화면을 큰 크기로 만들기 (스토어용 1024×1024 아이콘)
- [ ] 스토어 구독 연결 (RevenueCat), 구독하지 않은 사람은 앱을 못 쓰게 막기
- [ ] 가입 인증·비밀번호 재설정 메일 링크가 앱으로 돌아오게 하기 (지금은 웹 `login-test` 주소로 열려요. 웹에서 인증한 뒤 앱에서 로그인하면 돼요)
- [ ] 스윙 영상 저장·내보내기가 앱 안에서도 되는지 확인
- [ ] 이용약관·개인정보처리방침 페이지
- [ ] Apple Developer Program, Google Play Console 계정 만들고 심사 신청
