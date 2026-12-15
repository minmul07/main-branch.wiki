# API 요약

백엔드에 실제로 구현된 엔드포인트만 적었습니다. 서버를 띄운 뒤 `http://127.0.0.1:8000/docs`에서 직접 호출해 볼 수 있습니다. 상태 코드와 필드 의미는 저장소의 [API.md](https://github.com/minmul07/main-branch/blob/main/docs/API.md)가 기준입니다.

## 엔드포인트

| 메서드 | 경로 | 하는 일 | 성공 |
| --- | --- | --- | --- |
| GET | `/health` | 서버가 살아 있는지 확인 (DB는 보지 않음) | 200 |
| GET | `/subjects` | 과목 목록과 과목별 자료 수 | 200 |
| POST | `/subjects` | 과목 만들기 | 201 |
| DELETE | `/subjects/{id}` | 과목 삭제. 자료가 있으면 `?confirmed_name=과목명` 필요 | 204 |
| POST | `/documents` | PDF 업로드 (`multipart/form-data`: `file`, `subject_id`, `week_number`) | 201 |
| GET | `/documents?subject_id={id}` | 과목의 자료 목록 | 200 |
| GET | `/documents/{id}` | 자료 정보 | 200 |
| GET | `/documents/{id}/file` | 원본 PDF. Range 요청 지원 | 200 / 206 |
| GET | `/documents/{id}/processing` | 처리 상태 | 200 |
| POST | `/documents/{id}/processing/retry` | 실패한 처리 다시 시작 | 202 |
| DELETE | `/documents/{id}` | 자료와 원본, 메모 삭제 | 204 |
| GET | `/documents/{id}/notes` | 자료의 모든 메모 | 200 |
| GET | `/documents/{id}/pages/{page}/notes` | 한 페이지의 메모 | 200 |
| POST | `/documents/{id}/pages/{page}/notes` | 메모 쓰기 (`content`) | 201 |
| PATCH | `/notes/{id}` | 메모 고치기 (`content`) | 200 |
| DELETE | `/notes/{id}` | 메모 지우기 | 204 |
| GET | `/search?q=...` | 원문, OCR, 메모 통합 검색 | 200 |

`docs/API.md`에는 `GET /documents/{id}/pages/{page}`(페이지 텍스트 조회)도 나오지만 제안 단계이고 구현돼 있지 않습니다.

## 공통 규칙

경로와 폼의 ID, 주차, 페이지 번호는 양의 정수만 받습니다. `3.0`처럼 소수점이 붙어도 거절합니다.

- 없는 리소스: 404
- 잘못된 입력: 422

오류 본문 형식:

- 검증 오류: FastAPI 기본 형식(`detail` 배열)
- 그 밖의 오류: `{"detail": "문구"}`

문구는 바뀔 수 있으니 코드에서 문구로 분기하지 않습니다. 시각은 UTC이고 `Z`로 끝납니다.

## 자주 보는 응답

자료 정보:

```json
{
  "id": 1,
  "subject_id": 1,
  "week_number": 3,
  "filename": "3주차.pdf",
  "uploaded_at": "2026-11-01T00:00:00Z",
  "file_size_bytes": 245760,
  "page_count": 12
}
```

업로드 오류:

- 없는 과목: 404
- 크기 초과: 413
- PDF가 아님, 손상, 암호, 0페이지, 잘못된 파일명: 422
- 업로드 폴더 저장 실패: 500

처리 상태:

```json
{
  "document_id": 1,
  "status": "processing",
  "error_code": null,
  "page_kinds": null,
  "ocr_progress": { "completed": 2, "total": 8 }
}
```

- `ocr_progress`: OCR이 돌고 있을 때만 포함
- `page_kinds`: `completed`일 때만 채워짐. 페이지 순서대로 `text`, `image`, `blank`, `mixed`, `unknown` 중 하나
- 재시도: `failed` 상태에서만 가능. 그 밖의 상태에서 요청하면 409

메모:

```json
{
  "id": 5,
  "document_id": 1,
  "page_number": 3,
  "content": "힙 정렬 시간복잡도 다시 보기",
  "created_at": "2026-11-02T08:30:00Z",
  "updated_at": "2026-11-02T08:30:00Z"
}
```

메모에는 제목이 없고 본문 길이 제한도 없습니다.

- 모르는 필드(`title` 등): 422
- 자료의 `page_count`보다 큰 페이지 번호: 404

## 검색

| 파라미터 | 범위 | 설명 |
| --- | --- | --- |
| `q` | 1~100자 | 앞뒤 공백 제거. 공백뿐이거나 NUL 문자가 있으면 422 |
| `subject_id` | 양의 정수 | 지정하면 그 과목 안에서만 검색 |
| `offset` | 0 이상 | PDF 묶음 단위로 이어 받기. 프론트엔드가 쓰는 방식 |
| `page` | 1 이상 | 고정 길이 페이지 조회. 기본 1. `offset`과 같이 쓰면 422 |
| `limit` | 1~50 | 기본 50 |

```json
{
  "page": null,
  "total": 1,
  "has_next": false,
  "items": [{
    "source": "pdf",
    "note_id": null,
    "document_id": 4,
    "page_id": 130,
    "page_number": 21,
    "filename": "week1.pdf",
    "subject_id": 1,
    "subject_name": "자료구조",
    "week_number": 1,
    "snippet": "…DOUBLY LINKED LISTS 1. Before the delete…"
  }]
}
```

`source`는 `pdf`, `ocr`, `note` 중 하나입니다. 한 페이지가 원문과 OCR 양쪽에서 걸려도 결과는 한 번만 나옵니다. `offset`으로 받을 때 `has_next`가 참이면, 이전 `offset`에 이번에 받은 `items` 개수를 더해 다시 요청합니다.

## CORS

`CORS_ALLOWED_ORIGINS`에 적힌 주소만 허용합니다. 메서드는 GET, POST, PATCH, DELETE입니다. PDF.js가 Range 요청을 쓰기 때문에 `Range` 요청 헤더와 `Accept-Ranges`, `Content-Range`, `Content-Disposition` 응답 헤더를 열어 두었습니다.
