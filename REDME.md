`develop` 브랜치가 기본(Default) 브랜치로 정상 설정된 상태이므로, 팀원들에게 바로 복사해 공유(Notion, Discord, 카카오톡 등)할 수 있도록 공지서 형식으로 정리했습니다.

---

# [공지] seoulbizmap Git 브랜치 운영 규칙 및 작업 가이드

* **저장소 주소:** `[https://github.com/as12340629/seoulbizmap](https://github.com/as12340629/seoulbizmap)`
* **기본(Default) 브랜치:** `develop`



---

## 1. 브랜치 구조 및 역할

| 브랜치명 | 역할 | 직접 수정/Push 여부 |
| --- | --- | --- |
| **`main`** | 최종 배포 및 마일스톤 완료본 유지 | **절대 금지** (최종 단계에서 `develop` → `main` PR로만 병합) |
| **`develop`** | 팀원들의 기능 코드가 통합되는 개발 기준 브랜치 *(Default)* | **금지** (`feature` → `develop` PR로만 병합) |
| **`feature/기능명`** | 각 팀원이 개별 기능을 개발하는 작업 브랜치 | **허용** (개인 작업 후 Push) |

---

## 2. 팀원별 작업 순서 (소스트리 기준)

새 기능을 개발할 때마다 아래 5단계를 순서대로 진행합니다.

1. **원격 최신화 (`Fetch` & `Pull`)**
* 최초 1회는 저장소를 Clone하면 기본으로 `develop` 브랜치가 열립니다.
* 이미 Clone한 상태라면, 소스트리에서 `develop` 브랜치로 이동(체크아웃)한 뒤 `Pull`을 눌러 최신 코드를 받습니다.


2. **작업용 `feature` 브랜치 생성**
* 현재 브랜치가 `develop`인지 확인한 상태에서 상단 **`브랜치(Branch)`** 버튼을 눌러 새 브랜치를 생성합니다.
* **브랜치 네이밍 규칙:** 영문 소문자 + 하이픈(`-`) 사용 (한글 사용 금지)
* 예시: `feature/kakao-map`, `feature/bep-calculator`, `feature/seoul-api-batch`, `feature/login`




3. **코드 작업 → 커밋(Commit) → 푸시(Push)**
* 생성한 `feature/...` 브랜치에서 작업 후 커밋하고 `Push`합니다. (원격 저장소에 해당 `feature` 브랜치가 자동 생성됩니다.)


4. **GitHub에서 Pull Request(PR) 생성**
* GitHub 저장소에 접속해 상단의 **`Compare & pull request`** 버튼을 클릭합니다.
* 병합 방향이 `base: develop` ← `compare: feature/기능명`으로 되어 있는지 확인합니다.
* 작업 내용 요약(구현 기능, 변경 파일, 참고 사항)을 작성해 PR을 올립니다.


5. **리뷰 후 머지(Merge) 및 브랜치 정리**
* 검토 완료 후 `develop`에 머지되면, 화면의 **`Delete branch`** 버튼으로 완료된 원격 `feature` 브랜치를 삭제합니다.
* 다음 기능을 작업할 때는 반드시 1번(`develop` 이동 → `Pull` → 새 `feature` 생성)부터 다시 시작합니다.



---

## 3. 필수 준수 사항

* **`main` / `develop` 직접 Push 금지:** 모든 코드 반영은 `feature` 브랜치에서 PR을 통해서만 진행합니다.
* **커밋 메시지 형식 통일 (모노레포 구분):** 프론트(`seoulbizmap-front`)와 백엔드(`seoulbizmap-back`)가 한 저장소에 있으므로 커밋 앞에 영역과 작업 유형을 명시합니다.


* 형식: `[BE/FE] 타입: 작업 내용`
* 예시: `[BE] feat: 상권 추정매출 조회 API 구현`, `[FE] fix: 카카오맵 마커 렌더링 오류 수정`, `[BE] chore: application-secret 템플릿 추가`
* 주요 타입: `feat`(기능 추가), `fix`(버그 수정), `refactor`(리팩토링), `style`(UI/포맷), `chore`(설정/문서)


* **민감 정보 커밋 금지:** DB 비밀번호, 서울시 OpenAPI 키, 카카오 API 키가 포함된 파일(`application-secret.yml`, `.env` 등)은 절대 Git에 올리지 않습니다.
* **충돌(Conflict) 발생 시:** 무리하게 강제 푸시(`--force`)하지 말고 팀 채널에 바로 공유한 뒤 함께 해결합니다.

---

*(실무 참고: 공지 배포 전에 GitHub `Settings → Branches → Add branch ruleset`에서 `main`과 `develop` 브랜치에 **Require a pull request before merging** 규칙을 걸어두면, 팀원이 실수로 직접 Push하는 상황을 시스템 차원에서 원천 차단할 수 있습니다.)*