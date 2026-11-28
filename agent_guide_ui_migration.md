# AGENT_GUIDE_UI_MIGRATION.md

## 1. 프로젝트 개요 및 전환 목표 (Project Overview)
- **대상 시스템:** `w-hive` 프론트엔드 UI
- **전환 목표:** 기존 **WebSquare XML 기반 UI (`ui/**`)**를 **React.js (JavaScript 기반)** 컴포넌트 아키텍처로 전환
- **작업 방식:** AI 에이전트가 개별 화면 단위로 기존 XML(데이터맵/데이터리스트, Submission, UI 레이아웃, 스크립트 이벤트)을 분석한 뒤, 정해진 React 폴더 구조와 표준 패턴에 맞춰 순차적으로 코드를 생성·이관합니다.

---

## 2. WebSquare 화면 디렉토리 인벤토리 (`ui/` 기준)

에이전트는 아래 도메인 분류에 따라 화면을 탐색하고 React의 `src/pages/<domain>/` 경로로 매핑합니다.

| 도메인 폴더 | 원본 WebSquare 파일 목록 | React 타겟 경로 (`src/pages/...`) | 비고 / 화면 성격 |
| :--- | :--- | :--- | :--- |
| **`comn`** | `index.xml`, `login.xml`, `register.xml`, `user_login_id_send_email.xml`, `user_password_send_email.xml`, `message_box.xml`, `AuthTokenReCapTcha.html` | `src/pages/comn/`<br>(`src/components/common/` 분리 검토) | 메인 레이아웃, 인증/가입, 계정 찾기, 공통 알림/팝업 |
| **`works`** | `workspace.xml`, `project_add.xml` (`step01`~`03`, `step02_app_config`), `project_deploy_task_setting.xml` (`step01`~`03`), `project_import.xml` (`step01`), `project_setting.xml` (`step01`~`03`, `step02_app_config`) | `src/pages/works/` | 핵심 워크스페이스 및 프로젝트 생성/가져오기/설정 멀티스텝 마법사(Wizard) |
| **`build`** | `build.xml`, `check.xml`, `QRCode.xml` | `src/pages/build/` | 모바일 앱 빌드 실행, 환경 체크, 내부 배포용 QR 코드 뷰어 |
| **`deploy`** | `deploy.xml` | `src/pages/deploy/` | 스토어/내부 배포 실행 및 상태 제어 |
| **`history`** | `history_list.xml`, `history_detail.xml`, `deploy_history_list.xml`, `deploy_history_detail.xml` | `src/pages/history/` | 빌드 이력 및 배포 이력 목록/상세 조회 |
| **`manager`** | `userManager.xml`, `userManager_admin_list.xml`, `userManager_admin_detail.xml`, `userManager_domain_list.xml`, `userManager_domain_detail.xml`, `userManager_user_role_list.xml`, `userManager_user_role_detail.xml`, `userManager_workspace_role_detail.xml` | `src/pages/manager/` | 사용자, 관리자, 도메인, 역할(RBAC) 관리 |
| **`settings`** | `settings.xml`, `setting_branch_list.xml`, `setting_branch_detail.xml`, `setting_ftp_list.xml`, `setting_ftp_detail.xml`, `setting_vcs_list.xml`, `setting_vcs_detail.xml`, `setting_signingkey_list.xml`, `setting_signingkey_detail.xml`, `setting_signingkey_android_build_detail.xml`, `setting_signingkey_android_deploy_detail.xml`, `setting_signingkey_ios_certificate_detail.xml`, `setting_signingkey_ios_deploy_detail.xml`, `setting_signingkey_ios_profiles_detail.xml` *(※ `.xml` 빈 파일은 제외)* | `src/pages/settings/` | 브랜치, FTP, VCS, Android/iOS 서명키·인증서·프로파일 설정 |
| **`sample`** | `template.xml` | *(참고용 레퍼런스)* | 기존 WebSquare 표준 레이아웃/스크립트 패턴 파악용 (실제 서비스 배포 제외) |

---

## 3. 에이전트 분석 및 변환 규칙 (Agent Conversion Rules)

### 3.1. WebSquare $\rightarrow$ React 매핑 표준
1. **데이터 모델 (`w2:dataMap`, `w2:dataList`) $\rightarrow$ React State**
   - 단일 폼/검색 조건(`dataMap`)은 `useState` 객체 또는 폼 상태 훅으로 변환합니다.
   - 그리드/목록 데이터(`dataList`)는 배열 상태(`useState([])`)로 변환합니다.
2. **통신 (`xf:submission`) $\rightarrow$ API Service (`src/api/<domain>Api.js`)**
   - XML 내 `action` URL, `method`, 요청(`ref`)/응답(`target`) 매핑을 추출하여 도메인별 API 함수로 분리합니다.
   - 하드코딩된 내부 도메인/IP가 발견되면 환경변수(`import.meta.env.VITE_API_BASE_URL` 또는 `process.env.REACT_APP_API_URL`)를 사용하도록 치환합니다.
3. **UI 위젯 $\rightarrow$ React 공통 컴포넌트 (`src/components/common/`)**
   - `w2:gridView` $\rightarrow$ 공통 `DataTable` 컴포넌트 (컬럼 헤더, 바인딩 키, 클릭/더블클릭 이벤트 유지)
   - `xf:input`, `xf:select1`, `w2:inputCalendar` $\rightarrow$ 공통 Form 입력 컴포넌트로 매핑
   - `scwin.openPopup` / `message_box.xml` $\rightarrow$ 공통 `Modal` / `ConfirmDialog` 컴포넌트로 전환
4. **멀티스텝 화면 (`works` 도메인 특화 규칙)**
   - `project_add_step01~03`, `project_setting_step01~03` 등 단계별 XML은 하나의 부모 컨테이너(`ProjectAddPage.jsx`)와 단계별 하위 컴포넌트(`Step01.jsx`, `Step02.jsx`, `Step02AppConfig.jsx`, `Step03.jsx`)로 구조화해 스텝 간 상태를 공유합니다.

---

## 4. 에이전트 엄수 작업 규칙 (Strict Working Rules)

1. **단일 화면/단일 도메인 단위 작업 (One Screen per Turn):**
   - 프롬프트에서 지정한 **1개의 XML 파일(또는 1개의 리스트-상세 세트)**만 읽고 변환합니다. 전체 `ui/` 폴더를 한 번에 스캔하거나 일괄 변환하지 않습니다.
2. **선(先) 분석 요약, 후(後) 코드 생성 (Analyze First, Code Second):**
   - 변환 전 해당 XML에서 추출한 **[1) 사용 API 목록, 2) 주요 상태(DataMap/DataList), 3) 핵심 이벤트/검증 로직]**을 짧게 정리한 뒤 React 컴포넌트를 작성합니다.
3. **기존 공통 컴포넌트 우선 재사용:**
   - 새 컴포넌트를 만들기 전에 `src/components/common/`에 이미 생성된 테이블, 모달, 폼 컴포넌트가 있는지 먼저 확인하고 재사용합니다.
4. **기밀 및 하드코딩 제거 (Sanitization):**
   - 원본 XML/HTML/JS에 사내 내부 IP, 테스트 계정, 인증키 등이 포함되어 있더라도 React 코드에 절대 하드코딩하지 않습니다.
5. **불필요한 파일 제외:**
   - `ui/settings/.xml` 같은 비정상/빈 파일이나 `ui/sample/template.xml`은 분석 참고만 하고 프로덕션 페이지로 생성하지 않습니다.

---

## 5. 권장 전환 진행 순서 (Migration Roadmap)

1. **Phase 1 (기반 & 인증):** `sample/template.xml` 구조 파악 $\rightarrow$ 공통 레이아웃/컴포넌트 구축 $\rightarrow$ `comn` (`index`, `login`, `register`, `message_box`)
2. **Phase 2 (설정 & 관리 - 표준 CRUD 패턴):** `settings` (`list`/`detail` 패턴 정립) $\rightarrow$ `manager` (사용자/도메인/역할 관리)
3. **Phase 3 (핵심 워크플로우):** `works` (`workspace` 및 `project_add`, `project_setting`, `project_deploy_task_setting` 스텝 위자드)
4. **Phase 4 (실행 & 이력):** `build` (`build`, `check`, `QRCode`) $\rightarrow$ `deploy` (`deploy`) $\rightarrow$ `history` (`history_list/detail`, `deploy_history_list/detail`)