# 설치 및 배포 가이드

자신의 Microsoft 365 테넌트에 시작실 작업의뢰 현황판을 구성하는 절차입니다.

## 준비물

| 항목 | 비고 |
|------|------|
| Microsoft 365 계정 (Power Apps 포함 라이선스) | 프리미엄 라이선스 불필요 |
| SharePoint 사이트 1개 | 리스트 4개를 만들 권한 |
| Office 365 Outlook 커넥터 | 표준 커넥터 |
| Microsoft Teams (선택) | 탭 앱 배포 시 |

---

## 1. SharePoint 리스트 만들기

[`sharepoint/sharepoint_schema.md`](../sharepoint/sharepoint_schema.md)를 보고 아래 4개 리스트를 만듭니다.

1. `WorkRequests_DB`
2. `WorkRequestComments_DB`
3. `UserInfo_DB`
4. `Project_DB`

> 컬럼은 **영문 내부명으로 먼저 만든 뒤 표시 이름을 한글로 바꾸세요.** 처음부터 한글로 만들면 내부명이 인코딩된 문자열이 되어 수식 작성이 어려워집니다.

### 샘플 데이터 넣기 (선택)

[`sharepoint/sample_data/`](../sharepoint/sample_data/)의 CSV는 모두 가상의 이름과 `contoso.com` 이메일로 만든 테스트 데이터입니다.

- **UserInfo_DB / Project_DB**: 실제 운영 시 조직도·프로젝트 정보로 채워야 하므로 CSV를 참고해 직접 입력하거나 Excel에서 붙여넣기
- **WorkRequests_DB / WorkRequestComments_DB**: 화면 확인용. 운영 전 삭제

> 본인 계정으로 테스트하려면 `UserInfo_DB`에 본인 이메일 행을 추가하고 `직급2`를 바꿔 가며 일반 사용자·팀장 화면을 확인할 수 있습니다.

---

## 2. Power Apps 앱 만들기

1. Power Apps(또는 Teams > Power Apps 앱)에서 **빈 캔버스 앱**을 태블릿 레이아웃(1366 × 768)으로 만듭니다.
2. **데이터 추가**에서 다음을 연결합니다.
   - SharePoint: 4개 리스트
   - Office 365 Outlook
3. `WorkRequests_DB` 데이터 소스 이름을 **`das`** 로 바꿉니다. (수식이 이 이름을 사용)
4. [`powerapps/WorkRequest_Screen_fullcode.yaml`](../powerapps/WorkRequest_Screen_fullcode.yaml)의 내용을 트리 뷰에 붙여넣어 화면을 만듭니다.
   - YAML의 `Screens:` 아래 `WorkRequest_Screen:` 블록부터 복사
   - 트리 뷰 화면 목록에서 **우클릭 → 붙여넣기**(Paste code)
5. 붙여넣은 `WorkRequest_Screen`을 첫 화면으로 두고, 기본으로 생성된 빈 화면은 삭제합니다.

> 붙여넣기 기능과 YAML 형식은 Power Apps Studio 버전에 따라 다를 수 있습니다. 수식 오류가 나면 대부분 데이터 소스 이름(`das`)이나 컬럼 표시 이름이 달라서 생깁니다.

---

## 3. 환경 값 바꾸기

`WorkRequest_Screen.OnVisible`에서 아래 플레이스홀더를 자신의 값으로 바꿉니다.

```powerfx
// 앱 바로가기 URL — 게시 후 앱 상세 정보의 웹 링크
Set(
    varAppUrl,
    "https://apps.powerapps.com/play/e/<ENVIRONMENT_ID>/a/<APP_ID>?tenantId=<TENANT_ID>"
);

// 전체 조회 권한자
Set(
    varIsViewer,
    Lower(varMyEmail) = "viewer1@contoso.com" ||
    Lower(varMyEmail) = "viewer2@contoso.com" ||
    Lower(varMyEmail) = "viewer3@contoso.com"
);

// 작업자 (1인)
Set(varWorkerEmail, Lower("worker@contoso.com"));
```

| 값 | 어디서 확인 |
|----|-----------|
| `varAppUrl` | 앱을 한 번 게시한 뒤 앱 **세부 정보 → 웹 링크** |
| `varIsViewer` | 전체 현황을 봐야 하는 관리자 이메일 |
| `varWorkerEmail` | 시작실 작업자 이메일 |

---

## 4. 게시 및 Teams 배포

1. **저장 → 게시**
2. 앱 **공유**: 사용자 그룹에 앱 공유
3. **SharePoint 리스트 권한 확인**: 앱 사용자 전원이 4개 리스트에 *편집* 권한(최소 항목 추가·편집)이 있어야 합니다. 앱 공유만으로는 리스트 권한이 생기지 않습니다.
4. Teams 채널 → **탭 추가 → Power Apps → 앱 선택**

---

## 5. 동작 확인 체크리스트

| 역할 | 확인 항목 |
|------|----------|
| 일반 사용자 | 의뢰 등록 → 시작전에 "팀장 승인대기"로 표시, 팀장에게 메일 수신 |
| 일반 사용자 | 승인 전 의뢰 삭제·대리승인 버튼 표시 |
| 일반 사용자 | 진행중 컬럼에 다른 사람 의뢰도 보임, 완료 컬럼엔 본인 건만 보임 |
| 팀장 | 팀원 의뢰가 시작전에 보이고 승인/반려 가능, 반려 사유 미입력 시 경고 |
| 팀장 | 완료 컬럼에 팀원 건 전체 표시 |
| 작업자 | 수락대기 건 수락 → 진행중 이동, 완료 처리 → 완료 이동 |
| 전체조회자 | 진행중·완료 컬럼 전체 표시 |
| 공통 | 각 단계마다 `WorkRequestComments_DB`에 이력 1건 추가 |

> 혼자 테스트할 때는 `varWorkerEmail`을 임시로 본인 이메일로 바꾸거나 `UserInfo_DB`의 본인 `직급2` 값을 바꿔 역할을 전환할 수 있습니다. 테스트 후 원래 값으로 되돌리세요.
