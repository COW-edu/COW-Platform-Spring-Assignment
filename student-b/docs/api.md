# API 명세 (student-b)

모든 응답은 `{ "status", "code", "message", "data" }` 형식이며, 아래 응답 예시는 `data`만 적습니다.
삭제 성공 시 `data`는 `null`입니다.

| 필드 | 설명 |
|---|---|
| `status` | 성공 시 `"SUCCESS"`, 실패 시 `"FAIL"` |
| `code` | 실제 HTTP 상태 코드와 동일한 숫자 (예: `200`, `201`, `400`, `404`, `409`, `500`) |
| `message` | 성공 또는 실패 사유 메시지 |
| `data` | 응답 데이터 (실패 시 `null`) |

실패 응답 예시 (`404`)
```json
{ "status": "FAIL", "code": 404, "message": "프로젝트를 찾을 수 없습니다.", "data": null }
```

공통 실패: 요청 JSON 형식 오류·경로 변수 타입 오류 `400`, 예상하지 못한 서버 오류 `500`

# Admin

## 프로젝트

### POST /api/admin/projects
프로젝트를 생성한다.
- 요청
  ```json
  { "title": "2026 겨울 굿즈", "simpleDescription": "겨울 한정 굿즈", "detailDescription": "후드티, 머플러 판매", "deadline": "2026-12-31T23:59:59" }
  ```
- 응답 `201`
  ```json
  { "id": 1, "title": "2026 겨울 굿즈", "simpleDescription": "겨울 한정 굿즈", "detailDescription": "후드티, 머플러 판매", "status": "OPEN", "deadline": "2026-12-31T23:59:59", "closed": false, "products": [] }
  ```
- 실패: 필수값 누락, 마감일이 과거 `400`

### GET /api/admin/projects
프로젝트 목록을 조회한다.
- 응답 `200`
  ```json
  [ { "id": 1, "title": "2026 겨울 굿즈", "simpleDescription": "겨울 한정 굿즈", "status": "OPEN", "deadline": "2026-12-31T23:59:59", "closed": false } ]
  ```

### GET /api/admin/projects/{projectId}
프로젝트 상세와 소속 상품 목록을 조회한다.
- 요청: `/api/admin/projects/1`
- 응답 `200`
  ```json
  { "id": 1, "title": "2026 겨울 굿즈", "simpleDescription": "겨울 한정 굿즈", "detailDescription": "후드티, 머플러 판매", "status": "OPEN", "deadline": "2026-12-31T23:59:59", "closed": false,
    "products": [ { "id": 10, "name": "명지 후드티", "price": 39000 } ] }
  ```
- 실패: 프로젝트 없음 `404`

### PUT /api/admin/projects/{projectId}
프로젝트 정보를 수정한다.
- 요청: `/api/admin/projects/1`
  ```json
  { "title": "2026 겨울 굿즈", "simpleDescription": "겨울 한정 굿즈", "detailDescription": "마감 연장", "deadline": "2027-01-07T23:59:59" }
  ```
- 응답 `200`: 프로젝트 상세와 동일
- 실패: 필수값 누락, 마감일이 과거 `400`, 프로젝트 없음 `404`

### PATCH /api/admin/projects/{projectId}/status
프로젝트를 마감하거나 다시 연다.
- 요청: `/api/admin/projects/1/status`
  ```json
  { "status": "CLOSED" }
  ```
- 응답 `200`: 프로젝트 상세와 동일 (`"status": "CLOSED", "closed": true`)
- 참고: 마감일이 지난 프로젝트는 `OPEN`으로 바꿔도 `closed`가 `true`이다.
- 실패: 잘못된 status 값 `400`, 프로젝트 없음 `404`

### DELETE /api/admin/projects/{projectId}
프로젝트와 소속 상품·옵션, 그 상품을 담은 장바구니 항목을 삭제한다.
- 요청: `/api/admin/projects/1`
- 응답 `200`
- 실패: 프로젝트 없음 `404`

## 상품

### POST /api/admin/projects/{projectId}/products
프로젝트에 상품을 생성한다. (`stock`은 옵션이 없는 상품일 때만 사용, 생략 시 `0`)
- 요청: `/api/admin/projects/1/products`
  ```json
  { "name": "명지 후드티", "simpleDescription": "기모 후드티", "detailDescription": "자수 로고", "price": 39000, "stock": 0 }
  ```
- 응답 `201`
  ```json
  { "id": 10, "projectId": 1, "projectClosed": false, "name": "명지 후드티", "simpleDescription": "기모 후드티", "detailDescription": "자수 로고", "price": 39000, "stock": 0, "optionGroups": [] }
  ```
- 실패: 필수값 누락, 음수 가격·음수 재고 `400`, 프로젝트 없음 `404`

### GET /api/admin/products/{productId}
상품 상세와 옵션(재고 포함)을 조회한다.
- 요청: `/api/admin/products/10`
- 응답 `200`: user 상품 상세 조회와 동일
- 실패: 상품 없음 `404`

### PUT /api/admin/products/{productId}
상품 정보를 수정한다.
- 요청: `/api/admin/products/10`
  ```json
  { "name": "명지 후드티", "simpleDescription": "기모 후드티", "detailDescription": "자수 로고", "price": 35000, "stock": 0 }
  ```
- 응답 `200`: 상품 상세와 동일
- 실패: 필수값 누락, 음수 가격·음수 재고 `400`, 상품 없음 `404`

### DELETE /api/admin/products/{productId}
상품과 옵션, 이 상품을 담은 장바구니 항목을 삭제한다.
- 요청: `/api/admin/products/10`
- 응답 `200`
- 실패: 상품 없음 `404`

## 옵션

### POST /api/admin/products/{productId}/option-groups
상품에 옵션 group을 생성한다. (이미 장바구니에 담긴 이 상품의 항목은 주문 시 거부된다)
- 요청: `/api/admin/products/10/option-groups`
  ```json
  { "name": "사이즈" }
  ```
- 응답 `201`
  ```json
  { "id": 100, "name": "사이즈", "values": [] }
  ```
- 실패: 이름 누락 `400`, 상품 없음 `404`, 이름 중복 `409`

### PUT /api/admin/option-groups/{optionGroupId}
옵션 group 이름을 수정한다.
- 요청: `/api/admin/option-groups/100`
  ```json
  { "name": "사이즈(공용)" }
  ```
- 응답 `200`
  ```json
  { "id": 100, "name": "사이즈(공용)", "values": [] }
  ```
- 실패: 이름 누락 `400`, 옵션 group 없음 `404`, 이름 중복 `409`

### DELETE /api/admin/option-groups/{optionGroupId}
옵션 group과 소속 value, 그 value를 선택한 장바구니 항목을 삭제한다.
- 요청: `/api/admin/option-groups/100`
- 응답 `200`
- 실패: 옵션 group 없음 `404`

### POST /api/admin/option-groups/{optionGroupId}/values
옵션 group에 value와 재고를 생성한다.
- 요청: `/api/admin/option-groups/100/values`
  ```json
  { "name": "M", "stock": 20 }
  ```
- 응답 `201`
  ```json
  { "id": 1000, "name": "M", "stock": 20 }
  ```
- 실패: 필수값 누락, 음수 재고 `400`, 옵션 group 없음 `404`, 이름 중복 `409`

### PUT /api/admin/option-values/{optionValueId}
옵션 value의 이름과 재고를 수정한다.
- 요청: `/api/admin/option-values/1000`
  ```json
  { "name": "M", "stock": 30 }
  ```
- 응답 `200`
  ```json
  { "id": 1000, "name": "M", "stock": 30 }
  ```
- 실패: 필수값 누락, 음수 재고 `400`, 옵션 value 없음 `404`, 이름 중복 `409`

### DELETE /api/admin/option-values/{optionValueId}
옵션 value와 그 value를 선택한 장바구니 항목을 삭제한다.
- 요청: `/api/admin/option-values/1000`
- 응답 `200`
- 실패: 옵션 value 없음 `404`

# User

## 조회

### GET /api/projects
프로젝트 목록을 조회한다. (마감 여부 포함)
- 응답 `200`: admin 프로젝트 목록과 동일

### GET /api/projects/{projectId}
프로젝트 상세와 소속 상품 목록을 조회한다.
- 요청: `/api/projects/1`
- 응답 `200`: admin 프로젝트 상세와 동일
- 실패: 프로젝트 없음 `404`

### GET /api/products/{productId}
상품 상세와 옵션별 재고를 조회한다.
- 요청: `/api/products/10`
- 응답 `200`
  ```json
  { "id": 10, "projectId": 1, "projectClosed": false, "name": "명지 후드티", "simpleDescription": "기모 후드티", "detailDescription": "자수 로고", "price": 39000, "stock": null,
    "optionGroups": [
      { "id": 100, "name": "사이즈", "values": [ { "id": 1000, "name": "M", "stock": 20 }, { "id": 1001, "name": "L", "stock": 0 } ] },
      { "id": 101, "name": "색상", "values": [ { "id": 1010, "name": "네이비", "stock": 15 } ] } ] }
  ```
- 실패: 상품 없음 `404`

## 장바구니

### POST /api/carts
비회원 장바구니를 생성하고 토큰을 발급한다.
- 응답 `201`
  ```json
  { "cartToken": "3f2a9c1e-7b4d-4e2a-9a51-0c8d6f1b2e77" }
  ```

### GET /api/carts/{cartToken}
장바구니를 조회한다.
- 요청: `/api/carts/3f2a9c1e-...`
- 응답 `200`
  ```json
  { "items": [ { "cartItemId": 5, "productId": 10, "productName": "명지 후드티", "options": ["사이즈: M", "색상: 네이비"], "unitPrice": 39000, "quantity": 2, "lineTotal": 78000 } ],
    "totalPrice": 78000 }
  ```
- 실패: 장바구니 없음 `404`

### POST /api/carts/{cartToken}/items
옵션을 선택해 상품을 장바구니에 담는다. (옵션 없는 상품은 `optionValueIds: []`, 같은 상품·같은 옵션이 이미 있으면 수량을 더한다)
- 요청: `/api/carts/3f2a9c1e-.../items`
  ```json
  { "productId": 10, "optionValueIds": [1000, 1010], "quantity": 2 }
  ```
- 응답 `201`: 장바구니 조회와 동일
- 실패: 수량 1 미만, 옵션 group마다 1개씩 선택하지 않음, 같은 옵션 중복 선택 `400`, 장바구니·상품·옵션 없음 `404`, 마감된 프로젝트 `409`, 재고 부족 `409`

### PATCH /api/carts/{cartToken}/items/{cartItemId}
장바구니 항목의 수량을 변경한다.
- 요청: `/api/carts/3f2a9c1e-.../items/5`
  ```json
  { "quantity": 3 }
  ```
- 응답 `200`: 장바구니 조회와 동일
- 실패: 수량 1 미만 `400`, 장바구니·항목 없음(다른 장바구니의 항목 포함) `404`, 재고 부족 `409`

### DELETE /api/carts/{cartToken}/items/{cartItemId}
장바구니 항목을 삭제한다.
- 요청: `/api/carts/3f2a9c1e-.../items/5`
- 응답 `200`: 장바구니 조회와 동일
- 실패: 장바구니·항목 없음(다른 장바구니의 항목 포함) `404`

## 주문

### POST /api/orders
장바구니의 전체 상품을 구매한다. 하나라도 실패하면 전체 주문이 실패한다.
재고는 옵션 value(옵션 없는 상품은 상품) 단위로 장바구니 전체 수량을 합산해 확인하며, 성공하면 장바구니 항목을 비운다. (토큰은 유지)
- 요청
  ```json
  { "cartToken": "3f2a9c1e-7b4d-4e2a-9a51-0c8d6f1b2e77", "buyerName": "최진엽", "buyerPhone": "010-1234-5678" }
  ```
- 응답 `201`
  ```json
  { "orderId": 1, "items": [ { "productName": "명지 후드티", "optionText": "사이즈: M / 색상: 네이비", "unitPrice": 39000, "quantity": 2 } ],
    "totalPrice": 78000, "orderedAt": "2026-12-17T03:10:00" }
  ```
- 실패: 필수값 누락, 빈 장바구니 `400`, 장바구니 없음 `404`, 마감된 프로젝트 `409`, 재고 부족 `409`, 담은 뒤 옵션 구성이 변경된 상품 `409`
