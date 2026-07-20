# JUUN.J DPP Readiness 진단 설문

삼성물산 패션부문 × CARE ID · DPP 도입 컨설팅 1단계 현황 진단 설문입니다.
GitHub Pages로 배포되는 **정적 HTML 설문 폼**이며, 접근 암호 인증과 응답 수집은
**Google Apps Script(GAS) → Google Sheets**로 처리합니다.

설문은 **부서 자가선택 방식**입니다. 응답자가 소속 부서(소싱 / 기획(MD) / 물류 / IT / 보안 /
경영관리(ESG))를 고르면, 그 부서에 배정된 문항만 보여주고(부서별 라우팅), 제출 시 **부서별 탭**에
누적 저장됩니다. 접근 암호는 서버(Code.gs)에만 보관되어 HTML 소스에 노출되지 않습니다.

---

## 구조

```
index.html          ← 설문 폼 (GitHub Pages 진입점) [git 추적]
.nojekyll           ← Jekyll 처리 비활성화 [git 추적]
README.md           ← 이 문서 [git 추적]
apps-script/
  Code.gs           ← Google Apps Script 백엔드 (git 추적 제외 — GAS 편집기에서만 관리)
resource/           ← 내부 소스·운영 문서 (git 추적 제외)
  운영_가이드.md
  JUUN.J_DPP_Readiness_진단_v1.2_Final.html   (원본)
  [CARE ID] JUUNJ_DPP진단_부서별응답_v1.2.xlsx  (부서별 수동 취합 템플릿)
```

> `apps-script/Code.gs`(접근 암호 포함)와 `resource/`는 `.gitignore`로 저장소에 올라가지 않습니다.

---

## 화면 흐름

1. **표지 암호 입력** → 서버가 암호를 검증(`auth`). 통과해야 설문 진입.
2. **응답자 정보** → 소속 부서·직급/성명·관여도·담당 업무·소통 부서 (기획(MD)은 시즌 SKU 수·EU 수출 비중 추가).
3. **부서별 배정 문항** → B1~B10 / C·D·E 진단 점수 중 담당 영역만. 위험 인식(G)은 모든 부서 공통.
4. **응답 내용 확인(요약)** → **최종 제출** 시 GAS로 전송(`submit`).
5. **제출 완료** → 응답 내용 `.txt` 다운로드(백업) 제공.

---

## GAS 웹앱 배포 방법 (1회만 필요)

### 1단계. 새 스프레드시트 만들기

1. [Google Sheets](https://sheets.new)에서 새 스프레드시트를 만드세요.
2. URL에서 `/d/`와 `/edit` 사이의 ID를 복사합니다.
  예: `https://docs.google.com/spreadsheets/d/**<여기가 ID>**/edit`

### 2단계. Apps Script 코드 붙여넣기

1. 그 스프레드시트에서 **확장 프로그램 → Apps Script**를 엽니다.
2. 기존 코드를 모두 지우고 `apps-script/Code.gs` 전체를 붙여넣습니다.
3. 상단 `const SPREADSHEET_ID = "..."`를 1단계에서 복사한 ID로 교체합니다.
4. `const ACCESS_PASSWORD = "juunj2026";`를 **추측하기 어려운 강력한 값**으로 교체합니다.
5. 저장(Ctrl+S / Cmd+S).

### 3단계. 웹앱으로 배포

1. 오른쪽 위 **배포 → 새 배포**.
2. 유형: **웹앱**.
3. 실행 계정: **나(me)** / 액세스 권한: **모든 사용자(Anyone)**.
4. **배포** → Google 계정 권한 승인.
5. 완료 화면에서 **웹앱 URL**(`.../exec`로 끝나는 URL)을 복사.

### 4단계. index.html에 URL 연결

`index.html`에서 아래 줄을 찾아:

```js
const SHEET_ENDPOINT = "";
```

복사한 URL로 교체:

```js
const SHEET_ENDPOINT = "https://script.google.com/macros/s/.../exec";
```

저장 후 `main` 브랜치에 푸시하면 GitHub Pages에 자동 반영됩니다.

> ⚠️ GAS를 **재배포하면 `/exec` URL이 새로 발급**됩니다. 그때마다 `index.html`의 `SHEET_ENDPOINT`를 갱신하고 다시 push해야 합니다.

---

## GitHub Pages 배포

1. `git add index.html .nojekyll README.md .gitignore` → 커밋 → `git push -u origin main`.
2. GitHub 저장소 **Settings → Pages → Deploy from a branch → `main` / `root`** 저장.
3. 배포 URL: `https://mint-collection.github.io/careid-dpp-readiness/`

---

## 시트 구조

GAS가 **부서별로 별도 탭(시트)**을 자동 생성합니다(탭 이름 = 부서명, 알려지지 않은 부서명은 "기타" 탭).

- 헤더는 3행 계층 구조(섹션 / 서브섹션 / 항목명)로 자동 작성되고, 고정 열(제출일시·소속 부서·직급/성명·관여도·담당 업무)과 마지막 `RAW_JSON` 열은 세로 병합·상단 3행 고정됩니다.
- `RAW_JSON` 열에는 그 제출의 전체 payload(JSON)가 저장됩니다(디버깅·복원용).
- 제출 1건 = 1행, 제출할 때마다 **추가(append)**되며 기존 행은 덮어쓰지 않습니다 — 부서별 탭에 전체 이력이 누적됩니다.
- 부서별로 항상 같은 순서·항목 집합을 전송하므로 컬럼이 계속 정렬됩니다.

⚠️ 문항 구성을 바꾸면(컬럼 수 변동) 기존 탭의 헤더와 어긋날 수 있으니, 배포 전 해당 탭을 삭제(또는 헤더 3행만 지워 재생성)하세요.

---

## 접근 암호 변경

GAS 편집기 → `Code.gs` → `ACCESS_PASSWORD` 수정 → 저장 → 배포 관리 → 기존 배포 편집 → 새 버전 → 배포.
→ `/exec` URL이 바뀌면 `index.html`의 `SHEET_ENDPOINT`도 함께 갱신·재푸시하세요.

암호는 GAS 서버(Code.gs)에만 존재하며 HTML 소스에는 노출되지 않습니다. 참여자에게는 **개별적으로** 전달하세요.

---

## 배포 URL

`https://mint-collection.github.io/careid-dpp-readiness/`