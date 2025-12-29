# 점심 메뉴 노션 자동화 가이드

아래 설계는 "노션 폼으로 점심 메뉴를 선택하면 재고가 자동 차감되고 관리자 대시보드에서 재고/통계를 보는 시스템"을 최소 구성 → 고도화 순서로 제시합니다.

## A) 노션 DB 스키마

### 1. 메뉴 DB
- **이름 (Title)**
- **메뉴유형 (Select)**: 밥류 / 라면 / 기타
- **현재재고 (Number)**
- **초기재고 (Number)**
- **재고상태 (Formula 또는 Select)**: `if(prop("현재재고")<=0,"품절", if(prop("현재재고")<=2,"부족","충분"))`
- **활성여부 (Checkbox)**
- **이미지 (Files & media)**
- **단가 (Number, optional)**

### 2. 주문/기록 DB
- **제출시각 (Created time)**
- **이름/직원명 (People 또는 Select)**
- **밥류선택 (Relation → 메뉴 DB)**
- **라면/기타선택 (Relation → 메뉴 DB)**
- **수량 (Number)**: 기본값 1
- **처리상태 (Select)**: 접수 / 차감완료 / 취소
- **비고 (Text)**

## B) 뷰/폼 설정 단계

1. **폼(주문 입력)**
   - 표시 필드: 직원명, 밥류선택, 라면/기타선택, 수량(필요 시), 비고(선택).
   - 필터
     - 밥류선택: `메뉴유형 = "밥류" AND 활성여부 = true AND 현재재고 > 0`
     - 라면/기타선택: `메뉴유형 ∈ {라면, 기타} AND 활성여부 = true AND 현재재고 > 0`
   - 기본 처리상태 값: **접수**.

2. **관리자 대시보드 뷰** (메뉴 DB)
   - **품절/부족 우선 정렬**: 재고상태 기준 품절 → 부족 → 충분 순 정렬.
   - **남은 재고 테이블**: 이름, 메뉴유형, 현재재고, 재고상태, 활성여부.
   - **차감량/통계 뷰** (주문/기록 DB)
     - 오늘 주문 수: `제출시각 = Today` 필터 후 count.
     - 메뉴별 차감수량: 그룹을 밥류선택/라면·기타선택으로 설정, `처리상태 = 차감완료` 필터.
     - 사용자별 주문 수: 직원명 그룹, `처리상태 = 차감완료`.

## C) 자동화 방식 2안

### (1) 노션 자체 자동화(최소 구성)
- 노션 내장 **자동화 → When item added → Update page** 사용.
- 트리거: 주문/기록 DB에 새 아이템 생성 AND 처리상태 = 접수.
- 액션: 처리상태를 **차감완료**로 변경하고, 밥류선택/라면·기타선택 Relation의 현재재고를 각각 `-1` 업데이트.
- 한계: Relation 대상의 숫자 감소를 직접 지원하지 않아, **수동/반자동**으로만 가능(예: 관리자 확인 후 수동 차감). 완전 자동은 API 필요.

### (2) Notion API + 서버리스로 완전 자동화
- 트리거: 주문/기록 DB에서 **접수** 상태 신규/변경 이벤트를 주기적(5분 단위) 폴링 또는 Webhook(별도 서비스)으로 감지.
- 처리: 이미 **차감완료**인 주문은 건너뜀. **취소**로 변경 시 재고 +1 복원.
- 배포 예시: Cloudflare Worker, Vercel Serverless Function, 또는 Google Apps Script.

## D) Notion API 예시 (JavaScript, Cloudflare Worker)

### 환경변수
- `NOTION_TOKEN`: Notion Internal Integration Token.
- `ORDERS_DB_ID`: 주문/기록 DB ID.
- `MENU_DB_ID`: 메뉴 DB ID.

### 필수 권한
- 두 DB에 대해 Integration을 **공유(Share)** 해야 읽기/쓰기 가능.

### 코드 예시
```javascript
import { Client } from "@notionhq/client";

const notion = new Client({ auth: NOTION_TOKEN });

export default {
  async fetch(request, env) {
    const client = new Client({ auth: env.NOTION_TOKEN });
    await processOrders(client, env);
    return new Response("ok");
  },
};

async function processOrders(client, env) {
  const orders = await client.databases.query({
    database_id: env.ORDERS_DB_ID,
    filter: {
      and: [
        { property: "처리상태", select: { equals: "접수" } },
      ],
    },
  });

  for (const page of orders.results) {
    const { riceId, noodleId, qty } = await extractSelections(client, page);
    if (riceId) await decrementStock(client, riceId, qty);
    if (noodleId) await decrementStock(client, noodleId, qty);
    await updateStatus(client, page.id, "차감완료");
  }
}

async function extractSelections(client, orderPage) {
  const riceRel = orderPage.properties["밥류선택"]?.relation?.[0]?.id;
  const noodleRel = orderPage.properties["라면/기타선택"]?.relation?.[0]?.id;
  const qty = orderPage.properties["수량"]?.number ?? 1;
  return { riceId: riceRel, noodleId: noodleRel, qty };
}

async function decrementStock(client, menuPageId, qty) {
  const page = await client.pages.retrieve({ page_id: menuPageId });
  const current = page.properties["현재재고"].number ?? 0;
  const next = Math.max(0, current - qty);
  await client.pages.update({
    page_id: menuPageId,
    properties: {
      "현재재고": { number: next },
      "재고상태": { select: statusFromStock(next) },
    },
  });
}

function statusFromStock(stock) {
  if (stock <= 0) return { name: "품절" };
  if (stock <= 2) return { name: "부족" };
  return { name: "충분" };
}

async function updateStatus(client, pageId, status) {
  await client.pages.update({
    page_id: pageId,
    properties: { "처리상태": { select: { name: status } } },
  });
}
```

### 취소 로직 추가 (선택)
- 주문/기록 DB의 처리상태가 **취소**로 변경된 레코드만 필터링해 `decrementStock` 대신 `restoreStock`을 호출.
- Cloudflare Worker에서는 **Cron Trigger**를 사용해 5~15분 간격으로 실행하거나, Vercel/Netlify 스케줄러로 대체 가능.

### 테스트 방법
1. 메뉴 DB에 테스트 메뉴(현재재고 3) 생성 후 활성여부 = true.
2. 주문/기록 DB에서 폼으로 직원명이 주문(밥류/라면 중 택1) → 처리상태가 접수.
3. Worker를 수동 호출(fetch) 또는 Cron 실행 후, 메뉴 DB의 현재재고가 1 감소하고 처리상태가 차감완료인지 확인.
4. 처리상태를 취소로 변경 후 다음 실행에서 재고가 원복되는지 확인.

### 고도화 옵션
- 다중 수량 주문 지원: `수량`을 필수 입력으로 노출하고 `qty`만큼 차감.
- 재고 바닥 시 알림: Slack/Webhook 연동 후 `재고상태 = 부족/품절` 시 알림.
- 사용자별 제한: 하루 1회 주문 제한 로직 추가(주문/기록 DB에서 날짜별 count 후 거절 처리).
- 단가 사용: 차감 시 금액 합산 후 별도 **정산 DB**에 기록.
- 실시간 대시보드: Notion Sync → Google Sheets + Looker Studio 시각화.
