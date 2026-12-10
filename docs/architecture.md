# 설계 문서

시작실 작업의뢰 현황판의 상태 모델, 역할·권한, 이벤트 처리, 화면 구조와 주요 설계 결정을 정리합니다.

- [1. 전체 구조](#1-전체-구조)
- [2. 상태 모델](#2-상태-모델)
- [3. 역할과 권한](#3-역할과-권한)
- [4. 이벤트별 처리](#4-이벤트별-처리)
- [5. 화면 구조](#5-화면-구조)
- [6. 설계 결정](#6-설계-결정)
- [7. 위임(Delegation)과 성능](#7-위임delegation과-성능)

---

## 1. 전체 구조

```mermaid
flowchart LR
    U[사용자<br/>Teams 탭] --> APP[Power Apps<br/>Canvas App]
    APP -- 조회·Patch --> WR[(WorkRequests_DB)]
    APP -- 이력 Patch --> LOG[(WorkRequestComments_DB)]
    APP -- 로그인 이메일로 조회 --> UI[(UserInfo_DB)]
    APP -- 선택 목록 --> PJ[(Project_DB)]
    APP -- SendEmailV2 --> MAIL[Office 365 Outlook<br/>의뢰자·팀장·작업자]
```

서버 측 로직(Power Automate, 플러그인)은 없습니다. 상태 전환, 이력 기록, 메일 발송이 모두 버튼의 `OnSelect`에서 순차 실행됩니다.

---

## 2. 상태 모델

의뢰 상태는 세 컬럼의 조합으로 표현합니다.

- `Stage` — 칸반 컬럼 위치 (`Start` / `InProgress` / `Completed`)
- `ApprovalState` — 결재 진행 상태
- `CloseResult` — 종료 결과 (`WorkDone` / `Cancelled`)

```mermaid
flowchart LR
    subgraph S["시작전 · Stage=Start"]
        PL[PendingLeader<br/>팀장 승인대기]
        PW[PendingWorker<br/>작업자 수락대기]
    end
    subgraph P["진행중 · Stage=InProgress"]
        AW[AcceptedByWorker<br/>작업중]
    end
    subgraph C["완료 · Stage=Completed"]
        DONE[작업완료<br/>CloseResult=WorkDone]
        RL[팀장 반려<br/>CloseResult=Cancelled]
        RW[작업자 반려<br/>CloseResult=Cancelled]
    end

    NEW((의뢰 등록)) --> PL
    PL -- 팀장 승인 / 대리승인 --> PW
    PL -- 팀장 반려 --> RL
    PL -. 의뢰자 삭제 .-> DEL((삭제))
    PW -- 작업자 수락 --> AW
    PW -- 작업자 반려 --> RW
    AW -- 작업 완료 --> DONE
    AW -- 작업 중 반려 --> RW
```

`ApprovalState` 하나로도 상태를 구분할 수 있지만 `Stage`를 따로 둔 이유는 갤러리 필터를 **위임 가능한 단일 등호 조건**(`Stage = "InProgress"`)으로 만들기 위해서입니다.

---

## 3. 역할과 권한

### 역할 판단 (`WorkRequest_Screen.OnVisible`)

| 변수 | 판단 기준 |
|------|----------|
| `varIsWorker` | `varMyEmail = varWorkerEmail` (작업자 1인 하드코딩) |
| `varIsTeamLeader` | `UserInfo_DB.직급2 = "팀장"` |
| `varIsViewer` | 이메일 목록 하드코딩 (관리자·개발자) |
| 일반 사용자 | 위 어느 것도 아님 |

### 칸반 조회 범위

| 역할 | 시작전 | 진행중 | 완료 |
|------|--------|--------|------|
| 일반 사용자 | 본인 건 | **전체** | 본인 건 |
| 팀장 | 본인 건 + 팀원의 승인대기 건 | **전체** | 소속 팀 전체 |
| 작업자 | 작업자 수락대기 건 전체 | **전체** | 전체 |
| 전체조회자 | 본인 건 ※ | **전체** | 전체 |

※ 시작전 컬럼에는 아직 전체조회자 분기가 없습니다 ([development_log](../development_log.md) 알려진 이슈).

팀장의 "소속 팀"은 로그인 사용자의 현재 팀(`varMyTeam`)과 의뢰 등록 시점에 저장된 `RequesterTeamSnapshot`을 비교합니다.

### 상세 화면 액션 버튼

| 액션 카드 | 표시 조건 | 버튼 |
|----------|----------|------|
| 요청 처리 (`conRequesterAction`) | 본인 의뢰 + `Start` + `PendingLeader` | 대리승인, 의뢰 삭제 |
| 결재 처리 (`conLeaderAction`) | 팀장 + 같은 팀 + `Start` + `PendingLeader` | 승인, 반려(사유 필수) |
| 작업 처리 (`conWorkerAction`) | 작업자 + (`PendingWorker` 또는 `InProgress`) | 수락, 반려(사유 필수), 작업 완료 |

조회 권한과 처리 권한은 분리되어 있습니다. 진행중 건이 모두에게 보여도 작업 처리 버튼은 작업자에게만 보입니다.

---

## 4. 이벤트별 처리

모든 이벤트는 같은 패턴으로 동작합니다.

```
① Patch(das, ...)                     상태·처리자·시각 갱신
② Patch(WorkRequestComments_DB, ...)  이력 로그 1건 추가
③ Office365Outlook.SendEmailV2(...)    관련자 메일
④ Refresh → varSelectedRequest 재조회 → 토스트 표시
```

| 이벤트 | 컨트롤 | 변경 필드 | 로그 `CommentType` | 메일 수신자 |
|--------|--------|----------|-------------------|------------|
| 의뢰 등록 | `frmRequest.OnSuccess` | `RequestNo`, 요청자 스냅샷, `Stage=Start`, `ApprovalState=PendingLeader`, `ApproverEmail`, `SubmittedAt` | `Submit` | 팀장 |
| 팀장 승인 | `btnLeaderApprove` | `ApprovalState=PendingWorker`, `ApprovedAt/By` | `LeaderApprove` | 의뢰자, 작업자 |
| 팀장 반려 | `btnLeaderReject` | `Stage=Completed`, `RejectedByLeader`, `Cancelled`, `RejectReason` | `LeaderReject` | 의뢰자 |
| 대리 승인 | `btnSelfApproveYes` | `ApprovalState=PendingWorker`, `IsMySelfApproved=true` | `SelfApprove` | 작업자 |
| 작업자 수락 | `btnWorkerAccept` | `Stage=InProgress`, `AcceptedByWorker`, `Worker*`, `StartedAt` | `WorkerAccept` | 팀장, 의뢰자 |
| 작업자 반려 | `btnWorkerReject` | `Stage=Completed`, `RejectedByWorker`, `Cancelled`, `RejectReason` | `WorkerReject` | 팀장, 의뢰자 |
| 작업 완료 | `btnCompleteWork` | `Stage=Completed`, `CloseResult=WorkDone`, `CompletedAt` | `WorkComplete` | 의뢰자, 팀장, 작업자 |
| 의뢰 삭제 | `btnDeleteYes` | `Remove` + 해당 건 이력 `RemoveIf` | — | — |

모든 이벤트에서 `LastActionByName/Email/At`도 함께 갱신됩니다.

### 요청번호 생성

SubmitForm이 끝난 뒤 `OnSuccess`에서 `Self.LastSubmit.ID`로 번호를 만들어 다시 Patch합니다.

```
"WR-" & Text(Year(Now())) & "-" & Text(Self.LastSubmit.ID, "0000")
```

SharePoint ID는 중복되지 않으므로 별도 채번 리스트 없이 고유 번호를 얻습니다. 대신 연도가 바뀌어도 일련번호는 이어집니다.

---

## 5. 화면 구조

화면 전환 없이 **단일 스크린 + 팝업 레이어** 구조입니다. 팝업은 `Visible` 변수로 켜고 끕니다.

![메인 현황판 와이어프레임](images/main-board.svg)

```
WorkRequest_Screen
├─ Header_con_5            헤더
├─ Container11 / new_btn   [작업의뢰] 버튼
├─ con_searchFilter        필터 패널 (기간 · 검색 · 완료/반려 토글)
├─ galStart                시작전
├─ galInProgress           진행중
├─ galCompleted            완료
├─ conRequestPopup         상세(View) / 등록(New) 팝업
│   ├─ conRequestView      요약 · 상세 · 첨부 · 역할별 액션 카드
│   └─ confrmRequest       등록 폼 (frmRequest)
├─ conSelfApproveConfirmPopup
├─ conDeleteConfirmPopup
└─ conNotice               토스트 (Timer 3초)
```

### 카드 표시 규칙

- **상태 배지**: `ApprovalState`(+ `Stage`)로 문구·색 결정
- **마감일 색**: 지남 → 빨강, 3일 이내 → 주황, 그 외 → 회색
- **정렬**: 시작전 `SubmittedAt`, 진행중 `StartedAt`, 완료 `CompletedAt` 내림차순

---

## 6. 설계 결정

| 결정 | 이유 | 대가 |
|------|------|------|
| 프리미엄 없이 SharePoint + Outlook 표준 커넥터만 사용 | 사내 Power Apps 기본 라이선스 범위 | 서버 측 트랜잭션 없음, 메일은 처리자 계정으로 발송 |
| 메일을 Power Automate 대신 앱에서 직접 발송 | 흐름 관리 포인트 제거, 배포 단순화 | 발송 실패 시 재시도 로직 없음 |
| 요청자 조직 정보를 **스냅샷**으로 저장 | 조직 개편 후에도 의뢰 당시 소속 유지, 팀장 필터를 위임 가능한 텍스트 비교로 처리 | 팀 이동자의 과거 의뢰는 이전 팀 팀장에게 보임 |
| Person/LookUp 대신 **텍스트·숫자** 컬럼 | 위임·Patch 문법 단순화 | 참조 무결성은 앱이 보장 |
| 이력을 별도 로그 리스트에 기록 | 메인 리스트는 현재 상태만, 이력은 append-only | 리스트 2개를 함께 관리 |
| 작업자·전체조회자 이메일 하드코딩 | 작업자 1인 고정, 변경 빈도 극히 낮음 | 변경 시 앱 재게시 필요 → 권한 List 전환을 로드맵에 둠 |
| 단일 스크린 + 팝업 | 칸반 맥락을 유지한 채 상세 확인 | 스크린 YAML이 커짐 |

---

## 7. 위임(Delegation)과 성능

| 조건 | 위임 | 비고 |
|------|:---:|------|
| `Stage = "..."`, `ApprovalState = "..."` | ✓ | |
| `SubmittedAt >= varDateFrom` | ✓ | 기간 필터 |
| `RequesterEmail = varMyEmail`, `RequesterTeamSnapshot = varMyTeam` | ✓ | 역할 필터 |
| `Find(...)`, `in` (검색) | ✗ | 행 한도 내에서만 동작 |

검색 조건이 위임 불가이므로 각 갤러리 쿼리는 **데이터 행 한도**(기본 500, 최대 2000) 안에서 평가됩니다. 현재 의뢰 규모와 최대 180일 기간 필터로 문제없이 운영 중이며, 규모가 커지면 다음을 검토합니다.

- 앱 설정에서 데이터 행 한도를 2000으로 상향
- 검색을 `StartsWith`(위임 가능) 기반으로 전환
- 기간 필터 결과를 컬렉션에 캐싱한 뒤 로컬 검색
