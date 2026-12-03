# InspectFlow

시설 점검에 쓰던 한글·Word 점검표를 안드로이드 휴대폰에서 작성하는 앱입니다. 현장에서 측정값과 판정을 입력하면 원래 표의 해당 칸에 채워집니다. 같은 양식으로 다음 점검을 시작할 수 있고, 작성한 결과는 한글·Word 문서나 PDF로 저장해 공유할 수 있습니다.

**[Android용 APK 다운로드](https://github.com/Taeyoon-H/InspectFlow/releases/download/v1.5.2/InspectFlow-1.5.2.apk)** · Android 8.0 이상 · [릴리스 정보](https://github.com/Taeyoon-H/InspectFlow/releases/latest)

<p>
  <img src="docs/images/checklists.png" width="230" alt="점검표 목록에서 OO관 변전실 점검표로 새 점검을 시작하는 화면">
  <img src="docs/images/readings.png" width="230" alt="같은 점검표의 전압과 전류를 항목별로 입력하는 화면">
</p>

## 첫 점검 해보기

1. 휴대폰에서 APK를 내려받아 설치합니다. 앱을 열고 **기본 양식 추가 → OO관 변전실 점검표**를 선택하면 빈 양식이 열립니다.
2. **점검 시작**을 누르고 측정값과 판정을 입력합니다. **남은 측정값**을 누르면 아직 비어 있는 칸으로 바로 이동할 수 있습니다.
3. **결과 확인**에서 시설명·점검자 등 빠진 항목을 채웁니다. **보고서 내보내기 → PDF · 원본 표**를 선택해 작성한 점검표를 저장합니다.

내 양식이 있다면 첫 단계에서 **양식 가져오기 (한글·Word)**를 선택하세요. HWP 5.x, HWPX, DOCX를 지원합니다. **칸 연결 설정**에서 현장에서 쓸 칸과 입력 순서를 한 번 정해 두면 다음 점검에도 그대로 적용됩니다.

[실행 시연 영상](demo/walkthrough.mp4) · [연습용 한글 점검표](demo/oo-substation.hwp) · [같은 양식의 Word 파일](app/src/main/assets/oo-substation.docx)

## 더 알아보기

| 궁금한 점 | 문서 |
| --- | --- |
| 내 양식을 등록하거나 작성 중인 점검을 이어서 하려면? | [사용 안내서](docs/user-guide.md) |
| 기록과 사진은 어디에 저장되고, 배포 전에 무엇을 확인했나요? | [데이터 보관과 보안 점검 기록](SECURITY.md) |
| 문서의 칸과 입력값은 어떻게 연결되며, 소스에서 어떻게 빌드하나요? | [작동 원리와 개발 안내](docs/implementation.md) |
