# 제없알 아이템 트리

제목 없는 RPG 게임(제없알)의 **시세 · 드랍 · 재료 · 스킬**을 한 페이지에서 보는 단일 HTML 도구.

- 사이트: https://gunmong83.github.io/untitled-rpg-item-tree/
- 파일: `index.html` 하나로 완결 (외부 리소스 0, 오프라인 동작)

## 데이터 갱신

`index.html` 안의 `var DB0 = {...}` 가 전부입니다. 갱신은 두 가지 방법:

1. **웹에서 교체** — `/upload/main` 에 새 `index.html` 업로드 → Commit. 1~2분 뒤 Pages 자동 반영.
2. **국소 수정** — `data.json` 을 고친 뒤 빌드 스크립트로 `index.html` 재생성.

## 파일

| 파일 | 역할 |
|---|---|
| `index.html` | 배포본 (데이터 내장) |
| `data.json` | 데이터 원본 (아이템·스킬·몹·시세·체결) |
| `scan-state.json` | 거래 서버 탐색 상태 (스레드별 스캔 시각·댓글 수·체결 여부) |
| `scan-notes.md` | 탐색 절차·함정·소요 시간 (다음 스캔용) |

## 다음 스캔 (요약)

`scan-state.json` 과 현재 스레드 목록을 비교해 **새 스레드 + 마지막 활동이 바뀐 스레드만** 연다.
자세한 절차는 `scan-notes.md`.
