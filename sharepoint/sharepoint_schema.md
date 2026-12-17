# SharePoint List 스키마

앱은 4개의 SharePoint List를 사용합니다. 같은 사이트에 아래 구조로 리스트를 만들고, Power Apps에서 데이터 소스로 연결하세요.

| List | 앱 내 이름 | 용도 |
|------|-----------|------|
| [WorkRequests_DB](#workrequests_db-작업-의뢰) | `das` | 작업 의뢰 메인 데이터 |
| [WorkRequestComments_DB](#workrequestcomments_db-처리-이력-로그) | `WorkRequestComments_DB` | 상태 전환 이력 로그 |
| [UserInfo_DB](#userinfo_db-사용자-정보) | `UserInfo_DB` | 사용자 조직 정보 (팀·직급) |
| [Project_DB](#project_db-프로젝트-마스터) | `Project_DB` | 의뢰 등록 시 프로젝트 선택 목록 |

> **컬럼 생성 원칙**: 컬럼은 **영문 내부명으로 먼저 만들고 표시 이름만 한글로 변경**하세요. 한글로 바로 만들면 내부명이 `OData__xd504__xb85c...` 형태로 인코딩되어 수식에서 다루기 어렵습니다. (아래 Project_DB가 실제 그런 사례)
>
> 샘플 데이터는 [`sample_data/`](sample_data/)에 CSV로 있습니다.

---

## WorkRequests_DB (작업 의뢰)

### 사용자 입력 컬럼

| 내부명 | 표시 이름 | 타입 | 필수 | 설명 |
|--------|----------|------|:---:|------|
| `Title` | 제목 | 한 줄 텍스트 | ✓ | 작업명 (앱에서는 `제목`으로 참조) |
| `ProjectName` | 프로젝트명 | 한 줄 텍스트 | ✓ | `Project_DB`에서 선택한 프로젝트명 |
| `ProjectIDRef` | 프로젝트 ID | 숫자 | | `Project_DB.ID` 참조 (LookUp 컬럼 대신 숫자로 저장) |
| `RelatedModel` | 관련기종 | 한 줄 텍스트 | ✓ | 관련 기종·관리번호 (폼 DataField는 `RelatedModel0`) |
| `RequestDetail` | 의뢰 내용 | 여러 줄 텍스트 | ✓ | 품번·세부 작업 내용 |
| `RequestQty` | 수량 | 한 줄 텍스트 | ✓ | "3EA", "1세트"처럼 단위 포함 입력을 허용하려고 텍스트로 둠 |
| `DesiredDueDate` | 희망완료일 | 날짜 | ✓ | |
| (첨부 파일) | 첨부 파일 | 첨부 | | 리스트 기본 첨부 기능 사용 |

### 시스템 컬럼 (저장 시 앱이 자동 기록)

| 내부명 | 타입 | 기록 시점 | 설명 |
|--------|------|----------|------|
| `RequestNo` | 한 줄 텍스트 | 등록 | `WR-YYYY-NNNN` (NNNN = 리스트 ID) |
| `RequesterName` | 한 줄 텍스트 | 등록 | 요청자 이름 스냅샷 |
| `RequesterEmail` | 한 줄 텍스트 | 등록 | 요청자 이메일 (소문자) |
| `RequesterDeptSnapshot` | 한 줄 텍스트 | 등록 | 등록 시점 부문 |
| `RequesterTeamSnapshot` | 한 줄 텍스트 | 등록 | 등록 시점 팀 — 팀장 조회 범위 판단 기준 |
| `RequesterJobGradeSnapshot` | 한 줄 텍스트 | 등록 | 등록 시점 직급 |
| `Stage` | 한 줄 텍스트 | 전 단계 | `Start` / `InProgress` / `Completed` — 칸반 컬럼 |
| `ApprovalState` | 한 줄 텍스트 | 전 단계 | `PendingLeader` / `PendingWorker` / `AcceptedByWorker` / `RejectedByLeader` / `RejectedByWorker` |
| `CloseResult` | 한 줄 텍스트 | 종료 | `WorkDone`(완료) / `Cancelled`(반려) |
| `ApproverEmail` | 한 줄 텍스트 | 등록 | 같은 팀 팀장 이메일 (`UserInfo_DB` 조회) |
| `ApprovedByName` / `ApprovedByEmail` | 한 줄 텍스트 | 승인 | 실제 승인자 (팀장 또는 대리승인한 의뢰자) |
| `IsMySelfApproved` | 예/아니요 | 승인 | 의뢰자 대리 승인 여부 |
| `WorkerName` / `WorkerEmail` | 한 줄 텍스트 | 수락·반려 | 처리한 작업자 |
| `SubmittedAt` | 날짜 및 시간 | 등록 | 기간 필터 기준 |
| `ApprovedAt` | 날짜 및 시간 | 승인 | |
| `StartedAt` | 날짜 및 시간 | 수락 | 진행중 컬럼 정렬 기준 |
| `CompletedAt` | 날짜 및 시간 | 완료 | 완료 컬럼 정렬 기준 |
| `RejectedAt` | 날짜 및 시간 | 반려 | |
| `RejectedByName` / `RejectedByEmail` | 한 줄 텍스트 | 반려 | |
| `RejectReason` | 여러 줄 텍스트 | 반려 | 반려 사유 (필수 입력) |
| `HasAttachment` | 예/아니요 | 등록 | 첨부 존재 여부 |
| `LastActionByName` / `LastActionByEmail` | 한 줄 텍스트 | 매 처리 | 마지막 처리자 |
| `LastActionAt` | 날짜 및 시간 | 매 처리 | 마지막 처리 시각 |

> **왜 Choice가 아닌 텍스트인가?** `Stage`·`ApprovalState`는 앱에서만 값을 쓰기 때문에 Choice의 장점(입력 제한)이 없고, 텍스트는 `Filter`·`Patch` 문법이 단순하며 위임도 그대로 됩니다.

### 상태 조합

| 화면 컬럼 | Stage | ApprovalState | CloseResult | 배지 |
|----------|-------|---------------|-------------|------|
| 시작전 | Start | PendingLeader | — | 팀장 승인대기 |
| 시작전 | Start | PendingWorker | — | 작업자 수락대기 |
| 진행중 | InProgress | AcceptedByWorker | — | 작업중 |
| 완료 | Completed | AcceptedByWorker | WorkDone | 작업완료 |
| 완료 | Completed | RejectedByLeader | Cancelled | 팀장 반려 |
| 완료 | Completed | RejectedByWorker | Cancelled | 작업자 반려 |

---

## WorkRequestComments_DB (처리 이력 로그)

사용자 댓글이 아니라 **상태가 바뀔 때마다 앱이 자동으로 남기는 감사(audit) 로그**입니다.

| 내부명 | 타입 | 설명 |
|--------|------|------|
| `Title` | 한 줄 텍스트 | 고정값 `Comment` |
| `RequestID` | 숫자 | `WorkRequests_DB.ID` |
| `RequestTitle` | 한 줄 텍스트 | 의뢰 제목 스냅샷 |
| `RequestNo` | 한 줄 텍스트 | 의뢰 번호 |
| `CommentText` | 여러 줄 텍스트 | 로그 문장 (예: "OOO님이 작업을 수락하여 진행중 상태로 변경되었습니다.") |
| `CommentType` | 한 줄 텍스트 | `Submit` / `LeaderApprove` / `SelfApprove` / `LeaderReject` / `WorkerAccept` / `WorkerReject` / `WorkComplete` |
| `CommentByName` / `CommentByEmail` | 한 줄 텍스트 | 처리자 |
| `CommentRole` | 한 줄 텍스트 | `Requester` / `Leader` / `Worker` |
| `CommentAt` | 날짜 및 시간 | 처리 시각 |
| `IsSystemComment` | 예/아니요 | 시스템 로그 여부 (현재 모두 `true`) |
| `IsVisible` | 예/아니요 | 표시 여부 (향후 이력 타임라인 UI용) |

---

## UserInfo_DB (사용자 정보)

조직도 역할을 하는 참조 리스트입니다. 앱은 로그인 이메일로 1건을 찾아 팀·직급을 가져옵니다.

| 컬럼 (앱 참조명) | 타입 | 설명 |
|-----------------|------|------|
| `e-mail` | 한 줄 텍스트 | 로그인 계정 이메일 — 조회 키 (비교 시 `Lower` 처리) |
| `이름_한글` | 한 줄 텍스트 | 화면·메일에 쓰는 이름 (없으면 `User().FullName` 파싱) |
| `부문` | 한 줄 텍스트 | |
| `팀` | 한 줄 텍스트 | 팀장 조회 범위·승인자 결정 기준 |
| `직급2` | 한 줄 텍스트 | `팀장`이면 팀장 역할 부여 |

> 팀마다 `직급2 = "팀장"`인 사람이 1명이어야 승인자(`ApproverEmail`)가 올바르게 지정됩니다.

---

## Project_DB (프로젝트 마스터)

| 컬럼 (앱 참조명) | 타입 | 설명 |
|-----------------|------|------|
| `ID` | (기본) | `ProjectIDRef`로 저장 |
| `프로젝트명` | 한 줄 텍스트 | 선택 목록 표시값. 정렬 시 내부명 `OData__xd504__xb85c__xc81d__xd2b8__xba` 사용 |
| `업무_계정` | 한 줄 텍스트 | `제품개발` 또는 `기술개발`인 항목만 선택 목록에 노출 |

> 선택 목록에서 `추가분`은 제외되고, `기타`는 중복이 있어도 1건만 맨 아래에 표시됩니다.
