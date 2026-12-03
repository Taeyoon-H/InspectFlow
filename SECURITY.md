# 데이터 보관과 보안 점검 기록

InspectFlow는 선택한 양식의 사본, 점검 내용, 첨부 사진을 휴대폰의 앱 저장소에 보관합니다. 1.5.2 배포 APK에는 인터넷 권한이 없습니다. **보고서 내보내기**를 누르면 선택한 위치에 파일이 생기고, **저장한 문서 공유**를 누르면 선택한 앱에 해당 파일을 읽을 권한이 전달됩니다. 앱 삭제나 기기 교체 전에 보관할 결과물은 파일로 내보내세요. [보고서 저장·공유 코드](app/src/main/java/kr/ac/kw/inspectflow/ResultActivity.java)

## 1.5.2에서 확인한 문서 접근 보호

- **외부 문서 열기** — 파일 선택기와 외부 앱에서는 외부 문서 제공자의 `content` URI를 받습니다. 앱 자체 파일 제공자의 URI는 업무 프로필 번호가 붙어도 외부 입력에서 거절합니다. 저장한 보고서는 앱 내부 전용 화면을 통해 다시 엽니다. [문서 접근 검사](app/src/main/java/kr/ac/kw/inspectflow/AppFiles.java) · [미리보기](app/src/main/java/kr/ac/kw/inspectflow/HangulPreviewActivity.java) · [회귀 테스트](app/src/test/java/kr/ac/kw/inspectflow/DocumentAccessTest.java)
- **파일과 미리보기** — 외부 양식 가져오기는 24 MiB로 제한합니다. DOCX·HWPX 본문을 읽을 때 XML 크기를 제한하고 외부 엔터티 참조를 거절합니다. 미리보기 WebView는 네트워크 로드와 파일·콘텐츠 URL 접근을 차단합니다. [문서 읽기](app/src/main/java/kr/ac/kw/inspectflow/DocxTemplate.java) · [미리보기 설정](app/src/main/java/kr/ac/kw/inspectflow/PaperView.java)
- **파일 공유와 권한** — 파일 제공자의 공유 경로는 내부 보고서 폴더와 임시 카메라 폴더입니다. 앱이 선언한 시스템 권한은 점검 알림 표시와 재부팅 후 예약 복구에 쓰입니다. 배포 APK에는 AndroidX가 추가한 앱 전용 서명 권한도 있습니다. [공유 경로](app/src/main/res/xml/file_paths.xml) · [매니페스트](app/src/main/AndroidManifest.xml)

## 1.5.2 공개 전 확인 결과

2026-12-03에 [공개 앱 소스](https://github.com/Taeyoon-H/InspectFlow/tree/362b7724714863f5e5e6cae0deb58902cf94b46a)와 릴리스에 첨부한 시연 APK를 기준으로 확인했습니다.

| 확인 항목 | 방법과 결과 |
| --- | --- |
| 비밀키 노출 패턴 | Gitleaks 8.30.1 기본 규칙으로 공개 Git 이력을 검사했습니다. 일치 항목 0건. |
| 알려진 의존성 취약점 | Gradle이 `demoRuntimeClasspath`에서 선택한 Maven 패키지·버전 26개를 OSV에 조회했습니다. 조회 시점의 일치 항목 0건. 빌드 도구와 휴대폰 운영체제는 이 조회 범위에서 제외했습니다. |
| 문서 접근 및 변환 | `:app:testDemoUnitTest` 12개 통과. 외부 문서 제공자와 앱 자체 제공자를 구분하는 테스트 2개, 문서 처리·달력 계산 테스트 10개입니다. |
| Android 정적 분석 | `:app:lintDemo` 오류 0건, 경고 52건. 주요 미해결 경고는 아래에 기록했습니다. |
| 설치와 실행 | Android 14 에뮬레이터에 배포 APK를 설치하고, 기본 양식 추가에서 OO관 변전실 점검표를 열어 측정값 입력 화면까지 확인했습니다. |
| 배포 파일 | Android SDK Build Tools 34.0.0의 `apksigner verify`로 APK v2 서명을 확인했습니다. 같은 소스에서 다시 빌드한 APK와 배포 APK의 내부 파일 117개는 각각 내용이 같고 서명 인증서도 일치했습니다. |

**남아 있는 경고.** Lint는 HWP 처리 라이브러리 `hwplib 1.1.11`에서 TLS 인증서 검사 메서드 두 개가 비어 있다고 보고했습니다(`TrustAllX509TrustManager` 2건). 배포 APK의 매니페스트에는 `INTERNET` 권한이 없습니다. Android 12 이상에서 기기 이전·백업 규칙을 명시하라는 경고(`DataExtractionRules`)도 있습니다. 현재 매니페스트는 `allowBackup=false`를 사용합니다.

## 다운로드한 APK 확인하기

[1.5.2 릴리스](https://github.com/Taeyoon-H/InspectFlow/releases/tag/v1.5.2)의 `InspectFlow-1.5.2.apk`는 기존 시연판과 동일한 **개발용 인증서**로 서명한 시연 빌드입니다. 앱 디버깅은 꺼져 있습니다.

| 확인할 값 | SHA-256 |
| --- | --- |
| APK 파일 | `7d479a2067363614731b08e18915838def73df675dde698833df3684f44690eb` |
| 서명 인증서 | `7f472e355eade3582d600ee6641b3684325a7523778dc86b8ef9deb4ad1150e1` |

Windows에서 아래 첫 명령으로 파일 해시를 확인할 수 있습니다. Android SDK Build Tools가 설치된 환경에서는 두 번째 명령으로 서명과 인증서 지문을 확인합니다.

```powershell
Get-FileHash .\InspectFlow-1.5.2.apk -Algorithm SHA256
apksigner verify --verbose --print-certs InspectFlow-1.5.2.apk
```

[사용 안내서](docs/user-guide.md) · [빌드와 테스트 방법](docs/implementation.md#build)
