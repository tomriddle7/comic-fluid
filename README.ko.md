<div align="center">

[English](README.md) · **한국어**

# Comic Fluid

<img src="assets/app_icon.png" alt="Comic Fluid" width="160">

### Windows와 macOS를 위한 쾌적하고 몰입감 있는 만화·전자책 뷰어

**이미지 폴더, 압축 파일, PDF, EPUB을 하나의 깔끔한 데스크톱 앱에서 바로 열어보세요.**

[![최신 릴리스](https://img.shields.io/github/v/release/tomriddle7/comic-fluid?include_prereleases&style=flat-square&color=1464B0)](https://github.com/tomriddle7/comic-fluid/releases/latest)
[![다운로드](https://img.shields.io/github/downloads/tomriddle7/comic-fluid/total?style=flat-square&color=F3831E)](https://github.com/tomriddle7/comic-fluid/releases)
[![GitHub stars](https://img.shields.io/github/stars/tomriddle7/comic-fluid?style=flat-square&logo=github)](https://github.com/tomriddle7/comic-fluid/stargazers)
[![지원 OS](https://img.shields.io/badge/platform-Windows%20%7C%20macOS-555555?style=flat-square)](https://github.com/tomriddle7/comic-fluid/releases/latest)

<a href="https://github.com/tomriddle7/comic-fluid/releases/latest/download/comic-fluid-windows-x64.zip"><img alt="Windows 다운로드" src="https://img.shields.io/badge/Windows%20(x64%20ZIP)-1464B0?style=for-the-badge" height="40"></a> <a href="https://github.com/tomriddle7/comic-fluid/releases/latest/download/ComicFluid-macos-arm64.dmg"><img alt="macOS 다운로드" src="https://img.shields.io/badge/macOS%20(Apple%20Silicon)-F3831E?style=for-the-badge&logo=apple&logoColor=white" height="40"></a> <a href="https://github.com/tomriddle7/comic-fluid/releases/latest"><img alt="모든 릴리스 보기" src="https://img.shields.io/badge/All%20Releases-24292F?style=for-the-badge&logo=github&logoColor=white" height="40"></a>

[빠른 시작](#빠른-시작) · [주요 기능](#주요-기능) · [지원 포맷](#지원-포맷) · [단축키](#단축키) · [자주 묻는 질문 및 보안](#faq)

</div>

> [!IMPORTANT]
> Comic Fluid 공식 배포처: [tomriddle7/comic-fluid](https://github.com/tomriddle7/comic-fluid).
> 실행 파일은 반드시 공식 [Releases](https://github.com/tomriddle7/comic-fluid/releases)에서 내려받으시고, 함께 제공되는 `SHA256SUMS.txt`로 무결성을 확인해 주세요.

<!-- assets/demo.gif에 실행 화면 스크린샷이나 GIF를 추가한 뒤 주석을 해제하세요 -->
<!--
<div align="center">
<br />
<img src="assets/demo.gif" alt="Comic Fluid 데스크톱 실행 화면" width="960" />
<br /><br />
</div>
-->

<div align="center">

<table aria-label="Comic Fluid 바로가기">
<tr>
<td align="center" width="320">
  <a href="https://github.com/tomriddle7/comic-fluid/releases/latest">
    <strong>최신 베타 버전 다운로드</strong>
  </a><br />
  <sub>Windows (x64) · macOS (Apple Silicon) · SHA-256</sub>
</td>
<td align="center" width="320">
  <a href="https://github.com/tomriddle7/comic-fluid/issues/new/choose">
    <strong>버그 제보 및 기능 제안</strong>
  </a><br />
  <sub>GitHub Issues · 베타 피드백 · 포맷 요청</sub>
</td>
</tr>
</table>

</div>

---

**Comic Fluid**는 만화책, PDF, EPUB 전자책을 방해 없이 읽을 수 있도록 만든 데스크톱 뷰어입니다. 자동 숨김 UI, 도서별 개별 설정, 백그라운드 압축 해제 엔진으로 대용량 파일도 부드럽게 넘길 수 있습니다.

## 스크린샷

<table>
  <tr>
    <td align="center" width="50%">
      <img src="assets/screenshots/library.png" alt="Comic Fluid 서재 화면" width="100%" /><br />
      <sub><strong>서재 및 최근 읽은 책</strong> — 드래그 앤 드롭 열기 및 마지막 페이지 이어보기</sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/screenshots/comic_spread.png" alt="Comic Fluid 만화 두 쪽 보기" width="100%" /><br />
      <sub><strong>만화 · PDF 두 쪽 보기</strong> — 좌→우 / 우→좌 읽기 방향 및 양면 보기</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="assets/screenshots/epub_reader.png" alt="Comic Fluid EPUB 전자책 보기" width="100%" /><br />
      <sub><strong>EPUB 맞춤 보기</strong> — 6종 배경 테마, 글자 크기·줄간격·본문 폭 조절</sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/screenshots/viewer_controls.png" alt="Comic Fluid 빠른 설정 및 책갈피" width="100%" /><br />
      <sub><strong>방해 없는 컨트롤</strong> — 자동 숨김 상·하단 바, 도서별 설정 및 다중 책갈피</sub>
    </td>
  </tr>
</table>

## 빠른 시작

1. 상단 버튼 또는 [최신 릴리스](https://github.com/tomriddle7/comic-fluid/releases/latest)에서 운영체제에 맞는 파일을 내려받습니다.
2. **설치 및 실행:**
   - **Windows (10/11, x64):** `.zip` 압축을 푼 뒤 `comic_fluid.exe` 실행
   - **macOS (12+, Apple Silicon / Intel):** `.dmg`를 열어 **Comic Fluid**를 `응용 프로그램(Applications)` 폴더로 옮긴 뒤 실행
   - **Linux:** 데스크톱 빌드 추후 지원 예정
3. 이미지 폴더, 압축 파일, PDF, EPUB을 창에 **드래그 앤 드롭**하면 바로 읽을 수 있습니다.

## 주요 기능

| 영역 | 지원 내용 |
| --- | --- |
| **서재 및 이어보기** | 드래그 앤 드롭 열기, 최근 읽은 책 관리, 마지막 페이지 자동 저장 |
| **만화 · PDF 보기** | 한 쪽 / 두 쪽 보기, 표지 단독 보기, 읽기 방향 전환(좌→우 / 우→좌), 세로 스크롤 |
| **도서별 개별 설정** | 전역 기본값과 별개로 책마다 읽기 방향·두 쪽 보기 설정 유지 |
| **EPUB 맞춤 보기** | 6종 배경 테마(기본/흰색/세피아/회색/다크/검정), 글자 크기·줄간격·본문 폭 조절, 내장 폰트/CSS 지원, 각주 이동 및 이전 위치 복귀 |
| **데스크톱 편의성** | 마우스 호버 시 상·하단 바 자동 표시/숨김, 트랙패드·휠 입력 최적화, 다중 책갈피, 우클릭 메뉴 |

## 지원 포맷

| 분류 | 확장자 |
| --- | --- |
| **이미지 폴더** | `JPG`, `JPEG`, `PNG`, `APNG`, `BMP`, `GIF`, `WEBP`, `AVIF`, `JFIF` |
| **압축 파일** | `ZIP`, `CBZ`, `TAR`, `RAR`, `CBR` |
| **전자책 / 문서** | `PDF`, `EPUB` |

## 단축키

| macOS | Windows | 동작 |
| --- | --- | --- |
| `←` / `→` | `←` / `→` | 이전 / 다음 페이지 (길게 눌러 빠른 넘김) |
| `Cmd + R` | `Ctrl + R` | 읽기 방향 전환 (좌→우 ↔ 우→좌) |
| `Cmd + D` | `Ctrl + D` | 한 쪽 보기 ↔ 두 쪽 보기 전환 |
| `Cmd + B` | `Ctrl + B` | 현재 페이지 책갈피 추가 / 해제 |
| `F11` | `F11` | 전체화면 전환 |
| `Esc` / `Cmd + L` | `Esc` / `Ctrl + L` | 책 닫기 (서재로 돌아가기) |
| 마우스 우클릭 | 마우스 우클릭 | 빠른 설정 및 책갈피 메뉴 열기 |

<a id="faq"></a>

## 자주 묻는 질문 및 보안 안내

<details>
<summary><strong>Windows에서 "Windows의 PC 보호" 경고(SmartScreen)가 뜹니다</strong></summary>

베타 버전은 아직 유료 코드 서명이 적용되지 않아 SmartScreen 경고가 표시될 수 있습니다.

1. 파란색 경고 창 왼쪽의 **`추가 정보`** 를 클릭합니다.
2. 아래에 나타나는 **`실행`** 버튼을 눌러 앱을 시작합니다.

</details>

<details>
<summary><strong>macOS에서 "확인되지 않은 개발자" 또는 "손상되었기 때문에 열 수 없습니다"가 뜹니다</strong></summary>

베타 버전은 Apple 공증이 적용되지 않아 최초 실행 시 Gatekeeper 차단이 발생할 수 있습니다.

1. 경고 창에서 **`완료`** 또는 **`취소`** 를 누릅니다.
2. **`시스템 설정` → `개인정보 보호 및 보안`** 하단에서 Comic Fluid 옆 **`확인 없이 열기`** 를 클릭합니다.
3. *"손상되었기 때문에 열 수 없습니다"* 메시지가 뜬다면 **터미널(Terminal)**에서 아래 명령어를 입력한 뒤 다시 실행해 주세요.

~~~bash
xattr -cr "/Applications/Comic Fluid.app"
~~~

</details>

<details>
<summary><strong>다운로드한 파일의 무결성(SHA-256)은 어떻게 확인하나요?</strong></summary>

각 릴리스 페이지에 첨부된 `SHA256SUMS.txt` 값과 아래 명령어 출력값을 비교할 수 있습니다.

**Windows (PowerShell)**
~~~powershell
Get-FileHash .\comic-fluid-windows-x64.zip -Algorithm SHA256
~~~

**macOS (터미널)**
~~~bash
shasum -a 256 ~/Downloads/ComicFluid-macos-arm64.dmg
~~~

</details>

<details>
<summary><strong>7Z, LZH, TXT 포맷이나 Linux 버전도 지원 예정인가요?</strong></summary>

네이티브 `libarchive` 기반의 `7Z`·`LZH` 지원과 Linux 데스크톱 빌드를 순차적으로 준비하고 있습니다. 추가 요청은 [Issues](https://github.com/tomriddle7/comic-fluid/issues)에 남겨주세요.

</details>

---

[릴리스](https://github.com/tomriddle7/comic-fluid/releases) · [버그 제보](https://github.com/tomriddle7/comic-fluid/issues/new?template=bug_report.yml) · [기능 제안](https://github.com/tomriddle7/comic-fluid/issues/new?template=feature_request.yml) · [전체 이슈](https://github.com/tomriddle7/comic-fluid/issues)